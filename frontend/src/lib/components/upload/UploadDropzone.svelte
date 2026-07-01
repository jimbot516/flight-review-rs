<script lang="ts">
	let { onFileSelect } = $props<{ onFileSelect: (file: File) => void }>();

	let isDragOver = $state(false);
	let error = $state('');
	let fileInput: HTMLInputElement;

	function validateAndSelect(file: File) {
		if (!file.name.toLowerCase().endsWith('.ulg')) {
			error = 'Invalid file type. Please select a .ulg file.';
			return;
		}
		error = '';
		onFileSelect(file);
	}

	function handleDrop(e: DragEvent) {
		isDragOver = false;
		const file = e.dataTransfer?.files[0];
		if (file) validateAndSelect(file);
	}

	function handleFileInput(e: Event) {
		const input = e.target as HTMLInputElement;
		const file = input.files?.[0];
		if (file) validateAndSelect(file);
	}
</script>

<div>
	<button
		type="button"
		class="group relative flex min-h-[25rem] w-full cursor-pointer justify-center overflow-hidden rounded-[1.75rem] border border-slate-200/80 bg-white/78 px-6 py-10 text-left shadow-[0_24px_80px_rgba(15,23,42,0.10)] backdrop-blur-xl transition-all hover:-translate-y-0.5 hover:border-sky-200 hover:shadow-[0_28px_90px_rgba(14,165,233,0.16)] dark:border-white/8 dark:bg-[#101114] dark:shadow-[0_24px_80px_rgba(0,0,0,0.38)] dark:hover:border-[#7170ff]/35 {isDragOver
			? 'ring-2 ring-sky-400 dark:ring-[#7170ff]'
			: ''}"
		ondragover={(e) => {
			e.preventDefault();
			isDragOver = true;
		}}
		ondragleave={() => (isDragOver = false)}
		ondrop={(e) => {
			e.preventDefault();
			handleDrop(e);
		}}
		onclick={() => fileInput.click()}
	>
		<div class="pointer-events-none absolute inset-0 bg-[radial-gradient(circle_at_50%_0%,rgba(14,165,233,0.18),transparent_44%),linear-gradient(180deg,rgba(255,255,255,0.75),transparent)] opacity-80 dark:bg-[radial-gradient(circle_at_50%_0%,rgba(113,112,255,0.18),transparent_42%)]"></div>
		<div class="relative flex max-w-md flex-col items-center justify-center text-center">
			<div class="mb-6 flex size-16 items-center justify-center rounded-3xl border border-slate-200 bg-slate-950 text-white shadow-xl shadow-slate-950/15 transition-transform group-hover:scale-105 dark:border-white/10 dark:bg-[#191a1b] dark:text-[#f7f8f8]">
				<svg class="size-8" fill="none" viewBox="0 0 24 24" stroke-width="1.4" stroke="currentColor">
					<path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 005.25 21h13.5A2.25 2.25 0 0021 18.75V16.5m-13.5-9L12 3m0 0l4.5 4.5M12 3v13.5" />
				</svg>
			</div>
			<p class="text-xs font-semibold uppercase tracking-[0.22em] text-sky-600 dark:text-[#a5b4fc]">Drop zone</p>
			<h2 class="mt-3 text-2xl font-semibold tracking-[-0.03em] text-slate-950 dark:text-[#f7f8f8]">Add a flight log</h2>
			<p class="mt-3 text-sm leading-6 text-slate-500 dark:text-slate-400">
				Drag a PX4 <span class="font-semibold text-slate-700 dark:text-slate-200">.ulg</span> file here or click to open the file picker.
			</p>
			<div class="mt-7 inline-flex items-center rounded-full border border-slate-200 bg-white px-4 py-2 text-sm font-semibold text-slate-700 shadow-sm dark:border-white/10 dark:bg-[#191a1b] dark:text-slate-200">
				Choose file
				<svg class="ml-2 size-4 text-sky-500 dark:text-[#828fff]" fill="none" viewBox="0 0 24 24" stroke-width="1.8" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5 21 12m0 0-7.5 7.5M21 12H3" /></svg>
			</div>
			<p class="mt-4 text-xs text-slate-400 dark:text-slate-500">ULog files up to 500 MB</p>
		</div>
	</button>
	<input bind:this={fileInput} type="file" accept=".ulg" class="hidden" onchange={handleFileInput} />
	{#if error}
		<p class="mt-3 rounded-xl border border-red-200 bg-red-50 px-3 py-2 text-sm text-red-700 dark:border-red-500/20 dark:bg-red-500/10 dark:text-red-300">{error}</p>
	{/if}
</div>
