<script lang="ts">
	import { darkMode } from '$lib/stores/theme';
	import VersionBadge from './VersionBadge.svelte';

	let { currentPath } = $props<{ currentPath: string }>();

	let mobileMenuOpen = $state(false);

	const navLinks = [
		{ name: 'Upload', href: '/' },
		{ name: 'Browse', href: '/browse' },
		{ name: 'Stats', href: '/stats' }
	];

	function isActive(href: string, current: string): boolean {
		if (href === '/') return current === '/';
		return current.startsWith(href);
	}

	function closeMobileMenu() {
		mobileMenuOpen = false;
	}
</script>

<!-- Desktop sidebar -->
<div class="hidden lg:fixed lg:inset-y-0 lg:z-50 lg:flex lg:w-72 lg:flex-col">
	<div class="flex grow flex-col gap-y-6 overflow-y-auto border-r border-slate-200/70 bg-white/82 px-5 pb-5 shadow-[0_24px_80px_rgba(15,23,42,0.08)] backdrop-blur-xl dark:border-white/8 dark:bg-[#0b0c0f] dark:shadow-[0_24px_80px_rgba(0,0,0,0.38)]">
		<div class="flex h-20 shrink-0 items-center gap-3 border-b border-slate-200/70 dark:border-white/6">
			<div class="flex size-11 items-center justify-center rounded-2xl bg-slate-950 shadow-lg shadow-slate-950/10 dark:bg-[#191a1b] dark:ring-1 dark:ring-white/10">
				<img src="/flight-review-logo.svg" alt="Flight Review" class="h-8 w-auto invert dark:invert-0" />
			</div>
			<div class="min-w-0">
				<p class="text-sm font-semibold tracking-tight text-slate-950 dark:text-[#f7f8f8]">Flight Review</p>
				<p class="text-[11px] font-medium uppercase tracking-[0.2em] text-slate-500 dark:text-slate-500">PX4 Analytics</p>
			</div>
		</div>

		<nav class="flex flex-1 flex-col">
			<ul role="list" class="flex flex-1 flex-col gap-y-7">
				<li>
					<ul role="list" class="space-y-1.5">
						{#each navLinks as link}
							{@const active = isActive(link.href, currentPath)}
							<li>
								<a
									href={link.href}
									class="group flex items-center gap-x-3 rounded-xl px-3 py-2.5 text-sm font-medium transition-all {active
										? 'bg-slate-950 text-white shadow-lg shadow-slate-950/10 dark:bg-[#191a1b] dark:text-white dark:ring-1 dark:ring-white/10'
										: 'text-slate-600 hover:bg-white hover:text-slate-950 hover:shadow-sm dark:text-slate-400 dark:hover:bg-white/5 dark:hover:text-white'}"
								>
									{#if link.name === 'Upload'}
										<svg class="size-5 shrink-0 {active ? 'text-sky-300 dark:text-[#828fff]' : 'text-slate-400 group-hover:text-sky-500 dark:text-slate-500 dark:group-hover:text-[#828fff]'}" fill="none" viewBox="0 0 24 24" stroke-width="1.7" stroke="currentColor" aria-hidden="true">
											<path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 0 0 5.25 21h13.5A2.25 2.25 0 0 0 21 18.75V16.5m-13.5-9L12 3m0 0 4.5 4.5M12 3v13.5" />
										</svg>
									{:else if link.name === 'Browse'}
										<svg class="size-5 shrink-0 {active ? 'text-sky-300 dark:text-[#828fff]' : 'text-slate-400 group-hover:text-sky-500 dark:text-slate-500 dark:group-hover:text-[#828fff]'}" fill="none" viewBox="0 0 24 24" stroke-width="1.7" stroke="currentColor" aria-hidden="true">
											<path stroke-linecap="round" stroke-linejoin="round" d="M2.25 12.75V12A2.25 2.25 0 0 1 4.5 9.75h15A2.25 2.25 0 0 1 21.75 12v.75m-8.69-6.44-2.12-2.12a1.5 1.5 0 0 0-1.061-.44H4.5A2.25 2.25 0 0 0 2.25 6v12a2.25 2.25 0 0 0 2.25 2.25h15A2.25 2.25 0 0 0 21.75 18V9a2.25 2.25 0 0 0-2.25-2.25h-5.379a1.5 1.5 0 0 1-1.06-.44Z" />
										</svg>
									{:else if link.name === 'Stats'}
										<svg class="size-5 shrink-0 {active ? 'text-sky-300 dark:text-[#828fff]' : 'text-slate-400 group-hover:text-sky-500 dark:text-slate-500 dark:group-hover:text-[#828fff]'}" fill="none" viewBox="0 0 24 24" stroke-width="1.7" stroke="currentColor" aria-hidden="true">
											<path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 0 1 3 19.875v-6.75ZM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 0 1-1.125-1.125V8.625ZM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 0 1-1.125-1.125V4.125Z" />
										</svg>
									{/if}
									{link.name}
								</a>
							</li>
						{/each}
					</ul>
				</li>
				<li class="mt-auto space-y-4">
					<div class="rounded-2xl border border-slate-200/80 bg-slate-50/80 p-3 dark:border-white/8 dark:bg-[#101114]">
						<div class="flex items-center justify-between gap-3">
							<div>
								<p class="text-xs font-medium text-slate-900 dark:text-slate-200">Workspace theme</p>
								<p class="text-[11px] text-slate-500 dark:text-slate-500">{$darkMode ? 'Dark precision' : 'Light clarity'}</p>
							</div>
							<button
								onclick={() => darkMode.toggle()}
								class="rounded-full border border-slate-200 bg-white px-3 py-1.5 text-xs font-semibold text-slate-700 shadow-sm transition hover:border-sky-200 hover:text-sky-700 dark:border-white/10 dark:bg-[#191a1b] dark:text-slate-300 dark:hover:text-white"
								aria-label="Toggle dark mode"
							>
								{$darkMode ? 'Light' : 'Dark'}
							</button>
						</div>
					</div>
					<VersionBadge />
				</li>
			</ul>
		</nav>
	</div>
</div>

<!-- Mobile top bar -->
<div class="sticky top-0 z-40 flex items-center gap-x-4 border-b border-slate-200/70 bg-white/85 px-4 py-3 shadow-sm backdrop-blur-xl lg:hidden dark:border-white/8 dark:bg-[#0b0c0f]">
	<button type="button" class="-m-2.5 rounded-xl p-2.5 text-slate-700 hover:bg-slate-100 dark:text-slate-300 dark:hover:bg-white/5" aria-label="Open menu" onclick={() => (mobileMenuOpen = true)}>
		<svg class="size-6" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 6.75h16.5M3.75 12h16.5m-16.5 5.25h16.5" /></svg>
	</button>
	<div class="flex flex-1 items-center gap-3">
		<div class="flex size-9 items-center justify-center rounded-xl bg-slate-950 dark:bg-[#191a1b] dark:ring-1 dark:ring-white/10"><img src="/flight-review-logo.svg" alt="Flight Review" class="h-6 w-auto invert dark:invert-0" /></div>
		<span class="text-sm font-semibold tracking-tight text-slate-950 dark:text-white">Flight Review</span>
	</div>
	<button onclick={() => darkMode.toggle()} class="rounded-xl p-2 text-slate-500 hover:bg-slate-100 hover:text-slate-900 dark:text-slate-400 dark:hover:bg-white/5 dark:hover:text-white" aria-label="Toggle dark mode">
		{#if $darkMode}
			<svg class="size-5" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M12 3v2.25m6.364.386-1.591 1.591M21 12h-2.25m-.386 6.364-1.591-1.591M12 18.75V21m-4.773-4.227-1.591 1.591M5.25 12H3m4.227-4.773L5.636 5.636M15.75 12a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0Z" /></svg>
		{:else}
			<svg class="size-5" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" d="M21.752 15.002A9.72 9.72 0 0 1 18 15.75c-5.385 0-9.75-4.365-9.75-9.75 0-1.33.266-2.597.748-3.752A9.753 9.753 0 0 0 3 11.25C3 16.635 7.365 21 12.75 21a9.753 9.753 0 0 0 9.002-5.998Z" /></svg>
		{/if}
	</button>
</div>

{#if mobileMenuOpen}
	<div class="fixed inset-0 z-50 lg:hidden">
		<div class="fixed inset-0 bg-slate-950/70 backdrop-blur-sm" onclick={closeMobileMenu} role="presentation"></div>
		<div class="fixed inset-y-0 left-0 z-50 w-full max-w-xs overflow-y-auto border-r border-slate-200 bg-white px-5 pb-5 shadow-2xl dark:border-white/8 dark:bg-[#0b0c0f]">
			<div class="flex h-20 items-center justify-between">
				<div class="flex items-center gap-3"><div class="flex size-10 items-center justify-center rounded-xl bg-slate-950 dark:bg-[#191a1b]"><img src="/flight-review-logo.svg" alt="Flight Review" class="h-7 w-auto invert dark:invert-0" /></div><span class="text-sm font-semibold text-slate-950 dark:text-white">Flight Review</span></div>
				<button type="button" class="-m-2.5 rounded-xl p-2.5 text-slate-700 hover:bg-slate-100 dark:text-slate-300 dark:hover:bg-white/5" aria-label="Close menu" onclick={closeMobileMenu}><svg class="size-6" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" aria-hidden="true"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18 18 6M6 6l12 12" /></svg></button>
			</div>
			<nav class="mt-4">
				<ul role="list" class="space-y-1.5">
					{#each navLinks as link}
						{@const active = isActive(link.href, currentPath)}
						<li><a href={link.href} onclick={closeMobileMenu} class="block rounded-xl px-3 py-2.5 text-sm font-medium transition {active ? 'bg-slate-950 text-white dark:bg-[#191a1b]' : 'text-slate-600 hover:bg-slate-50 hover:text-slate-950 dark:text-slate-400 dark:hover:bg-white/5 dark:hover:text-white'}">{link.name}</a></li>
					{/each}
				</ul>
			</nav>
			<div class="mt-8"><VersionBadge /></div>
		</div>
	</div>
{/if}
