<script lang="ts">
	import { listLogs } from '$lib/api';
	import type { LogRecord } from '$lib/types';
	import { formatDuration, formatRelativeTime } from '$lib/utils/formatters';
	import { getHardwareName } from '$lib/utils/hardwareNames';
	import LoadingSpinner from '$lib/components/shared/LoadingSpinner.svelte';

	let logs = $state<LogRecord[]>([]);
	let loading = $state(true);
	let error = $state('');

	$effect(() => {
		loadLogs();
	});

	async function loadLogs() {
		loading = true;
		error = '';
		try {
			const res = await listLogs({ page: 1, limit: 5 });
			logs = res.logs;
		} catch (e) {
			error = e instanceof Error ? e.message : 'Failed to load recent logs';
		} finally {
			loading = false;
		}
	}

	function vehicleIconPath(type: string | null | undefined): string {
		switch (type?.toLowerCase()) {
			case 'multirotor': return '/icons/quadrotor.svg';
			case 'fixed wing': return '/icons/fixedwing.svg';
			case 'vtol': return '/icons/vtol.svg';
			case 'rover': return '/icons/rover.svg';
			case 'boat': return '/icons/submarine.svg';
			case 'submarine': return '/icons/submarine.svg';
			default: return '/icons/unknown.svg';
		}
	}

	function parseLocation(name: string | null | undefined): { city: string | null; country: string | null; flag: string | null } | null {
		if (!name) return null;
		const ccMatch = name.match(/\[([A-Z]{2})\]$/);
		const cc = ccMatch ? ccMatch[1] : null;
		const clean = ccMatch ? name.replace(/\s*\[[A-Z]{2}\]$/, '') : name;
		const parts = clean.split(', ');
		const city = parts.length > 1 ? parts[0] : null;
		const country = parts.length > 1 ? parts.slice(1).join(', ') : parts[0];
		const flag = cc ? String.fromCodePoint(...[...cc].map(c => 0x1F1E6 + c.charCodeAt(0) - 65)) : null;
		return { city, country, flag };
	}
</script>

<div>
	<div class="mb-5 flex items-center justify-between gap-4">
		<div>
			<p class="text-xs font-semibold uppercase tracking-[0.2em] text-slate-400 dark:text-slate-500">Activity</p>
			<h2 class="mt-1 text-lg font-semibold tracking-[-0.02em] text-slate-950 dark:text-[#f7f8f8]">Recent uploads</h2>
		</div>
		<a href="/browse" class="rounded-full border border-slate-200 bg-white px-3 py-1.5 text-xs font-semibold text-slate-600 shadow-sm transition hover:border-sky-200 hover:text-sky-700 dark:border-white/10 dark:bg-[#191a1b] dark:text-slate-300 dark:hover:text-white">Browse all</a>
	</div>

	{#if loading}
		<div class="flex justify-center py-10">
			<LoadingSpinner size="md" />
		</div>
	{:else if error}
		<p class="rounded-2xl border border-slate-200 bg-slate-50 px-4 py-5 text-sm text-slate-500 dark:border-white/8 dark:bg-[#101114] dark:text-slate-400">{error}</p>
	{:else if logs.length === 0}
		<p class="rounded-2xl border border-dashed border-slate-200 bg-slate-50/70 px-4 py-8 text-center text-sm text-slate-500 dark:border-white/10 dark:bg-[#101114] dark:text-slate-400">No logs uploaded yet.</p>
	{:else}
		<ul role="list" class="space-y-2.5">
			{#each logs as log (log.id)}
				{@const loc = parseLocation(log.location_name)}
				<li>
					<a href="/log/{log.id}" class="group flex items-center gap-x-3 rounded-2xl border border-transparent bg-white/70 p-3 shadow-sm transition hover:-translate-y-0.5 hover:border-sky-200/70 hover:shadow-md dark:bg-[#101114] dark:hover:border-[#7170ff]/25">
						<div class="flex size-11 shrink-0 items-center justify-center rounded-2xl bg-slate-100 ring-1 ring-slate-200/70 dark:bg-[#191a1b] dark:ring-white/8">
							<img src={vehicleIconPath(log.vehicle_type)} alt={log.vehicle_type ?? ''} class="size-7 opacity-70 dark:invert" />
						</div>

						<div class="min-w-0 flex-1">
							<div class="flex items-center gap-x-2">
								<p class="truncate text-sm font-semibold text-slate-950 dark:text-slate-100">{log.vehicle_type || log.sys_name || 'Unknown'}</p>
								{#if log.ver_hw}
									<span class="hidden items-center rounded-full bg-slate-100 px-2 py-0.5 text-[10px] font-medium text-slate-500 ring-1 ring-slate-200 sm:inline-flex dark:bg-[#191a1b] dark:text-slate-400 dark:ring-white/8">{getHardwareName(log.ver_hw)}</span>
								{/if}
							</div>
							<p class="mt-0.5 truncate text-xs text-slate-500 dark:text-slate-500">{log.ver_sw_release_str || 'Unknown version'} · {formatDuration(log.flight_duration_s)}</p>
						</div>

						<div class="shrink-0 text-right">
							{#if loc}
								<div class="flex items-center justify-end gap-1.5">
									{#if loc.flag}<span class="text-sm">{loc.flag}</span>{/if}
									<span class="max-w-24 truncate text-xs font-medium text-slate-700 dark:text-slate-300">{loc.city ?? loc.country}</span>
								</div>
							{/if}
							<p class="mt-1 flex items-center justify-end gap-1 text-[10px] text-slate-400 dark:text-slate-500">
								<svg class="size-3" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>
								{formatRelativeTime(log.created_at)}
							</p>
						</div>
					</a>
				</li>
			{/each}
		</ul>
	{/if}
</div>
