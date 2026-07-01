<script lang="ts">
	import type { UploadOptions, UploadResponse } from '$lib/types';
	import { uploadLog } from '$lib/api';
	import ErrorBanner from '$lib/components/shared/ErrorBanner.svelte';
	import UploadDropzone from '$lib/components/upload/UploadDropzone.svelte';
	import UploadForm from '$lib/components/upload/UploadForm.svelte';
	import UploadProgress from '$lib/components/upload/UploadProgress.svelte';
	import UploadResult from '$lib/components/upload/UploadResult.svelte';
	import RecentLogs from '$lib/components/upload/RecentLogs.svelte';

	type UploadState = 'idle' | 'selected' | 'uploading' | 'done' | 'error';

	let uploadState = $state<UploadState>('idle');
	let selectedFile = $state<File | null>(null);
	let progress = $state(0);
	let uploadStatus = $state('uploading');
	let result = $state<UploadResponse | null>(null);
	let errorMessage = $state('');
	let abortFn = $state<(() => void) | null>(null);

	function handleFileSelect(file: File) {
		selectedFile = file;
		uploadState = 'selected';
		errorMessage = '';
	}

	async function handleSubmit(opts: UploadOptions) {
		if (!selectedFile) return;

		uploadState = 'uploading';
		progress = 0;
		uploadStatus = 'uploading';
		errorMessage = '';

		const { promise, abort } = uploadLog(selectedFile, opts, (pct) => {
			progress = pct;
			if (pct >= 100) {
				uploadStatus = 'converting';
			}
		});

		abortFn = abort;

		try {
			result = await promise;
			uploadState = 'done';
		} catch (e) {
			if (e instanceof Error && e.message === 'Network error') {
				errorMessage = 'Upload cancelled or network error.';
			} else {
				errorMessage = e instanceof Error ? e.message : 'Upload failed';
			}
			uploadState = 'error';
		} finally {
			abortFn = null;
		}
	}

	function handleCancel() {
		abortFn?.();
		abortFn = null;
		uploadState = 'selected';
		progress = 0;
		uploadStatus = 'uploading';
	}

	function handleUploadAnother() {
		uploadState = 'idle';
		selectedFile = null;
		result = null;
		progress = 0;
		uploadStatus = 'uploading';
		errorMessage = '';
	}
</script>

<div class="mx-auto max-w-6xl px-4 py-8 sm:px-6 lg:px-10 lg:py-12">
	<section class="mb-8 overflow-hidden rounded-[2rem] border border-white/70 bg-white/75 p-6 shadow-[0_24px_80px_rgba(15,23,42,0.10)] backdrop-blur-xl dark:border-white/8 dark:bg-[#101114] dark:shadow-[0_24px_80px_rgba(0,0,0,0.38)] sm:p-8">
		<div class="flex flex-col gap-8 lg:flex-row lg:items-end lg:justify-between">
			<div class="max-w-2xl">
				<div class="mb-5 inline-flex items-center gap-2 rounded-full border border-sky-200/70 bg-sky-50/80 px-3 py-1 text-xs font-semibold uppercase tracking-[0.2em] text-sky-700 dark:border-[#7170ff]/25 dark:bg-[#7170ff]/10 dark:text-[#a5b4fc]">
					<span class="size-1.5 rounded-full bg-emerald-400 shadow-[0_0_16px_rgba(16,185,129,0.7)]"></span>
					Flight data workspace
				</div>
				<h1 class="max-w-2xl text-4xl font-semibold tracking-[-0.04em] text-slate-950 dark:text-[#f7f8f8] sm:text-5xl">
					Upload, inspect, and share PX4 flight logs.
				</h1>
				<p class="mt-4 max-w-xl text-base leading-7 text-slate-600 dark:text-slate-400">
					A cleaner command center for converting ULog files into rich browser-based analytics, plots, and diagnostics.
				</p>
			</div>

			<div class="grid min-w-0 grid-cols-3 gap-3 rounded-3xl border border-slate-200/80 bg-slate-50/70 p-3 dark:border-white/8 dark:bg-black/20">
				<div class="rounded-2xl bg-white p-3 shadow-sm dark:bg-[#191a1b]">
					<p class="text-[10px] font-semibold uppercase tracking-[0.16em] text-slate-400">Format</p>
					<p class="mt-1 text-sm font-semibold text-slate-950 dark:text-white">ULog</p>
				</div>
				<div class="rounded-2xl bg-white p-3 shadow-sm dark:bg-[#191a1b]">
					<p class="text-[10px] font-semibold uppercase tracking-[0.16em] text-slate-400">Pipeline</p>
					<p class="mt-1 text-sm font-semibold text-slate-950 dark:text-white">Parquet</p>
				</div>
				<div class="rounded-2xl bg-white p-3 shadow-sm dark:bg-[#191a1b]">
					<p class="text-[10px] font-semibold uppercase tracking-[0.16em] text-slate-400">Review</p>
					<p class="mt-1 text-sm font-semibold text-slate-950 dark:text-white">Browser</p>
				</div>
			</div>
		</div>
	</section>

	<div class="grid gap-8 xl:grid-cols-[minmax(0,1.25fr)_minmax(360px,0.75fr)]">
		<section class="min-w-0">
			{#if uploadState === 'error' && errorMessage}
				<div class="mb-6">
					<ErrorBanner message={errorMessage} onRetry={() => { uploadState = 'selected'; errorMessage = ''; }} />
				</div>
			{/if}

			{#if uploadState === 'idle'}
				<UploadDropzone onFileSelect={handleFileSelect} />
			{:else if uploadState === 'selected' || uploadState === 'error'}
				{#if selectedFile}
					<UploadForm file={selectedFile} onSubmit={handleSubmit} disabled={false} />
				{/if}
			{:else if uploadState === 'uploading'}
				<UploadProgress progress={progress} status={uploadStatus} onCancel={handleCancel} />
			{:else if uploadState === 'done' && result}
				<UploadResult {result} onUploadAnother={handleUploadAnother} />
			{/if}
		</section>

		<aside class="min-w-0 rounded-[1.5rem] border border-white/70 bg-white/72 p-5 shadow-[0_18px_60px_rgba(15,23,42,0.08)] backdrop-blur-xl dark:border-white/8 dark:bg-[#101114] dark:shadow-[0_18px_60px_rgba(0,0,0,0.32)]">
			<RecentLogs />
		</aside>
	</div>
</div>
