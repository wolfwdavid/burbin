<script>
	import ThemeToggle from './ThemeToggle.svelte';
	import { base } from '$app/paths';

	let { onToggleSidebar } = $props();
</script>

<header class="sticky top-0 z-40 w-full border-b border-gray-200 dark:border-gray-800 bg-white/80 dark:bg-[#111]/80 backdrop-blur-sm">
	<div class="mx-auto flex h-14 max-w-screen-2xl items-center justify-between px-4 lg:px-6">
		<div class="flex items-center gap-3">
			<button
				onclick={onToggleSidebar}
				class="lg:hidden rounded-lg p-2 hover:bg-gray-100 dark:hover:bg-gray-800"
				aria-label="Toggle sidebar"
			>
				<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><line x1="3" y1="12" x2="21" y2="12"/><line x1="3" y1="6" x2="21" y2="6"/><line x1="3" y1="18" x2="21" y2="18"/></svg>
			</button>
			<a href="{base}/" class="flex items-center gap-2">
				<img src="{base}/branding/logo.svg" alt="Shipping Cost Optimization" class="h-8 dark:hidden" />
				<img src="{base}/branding/logo-dark.svg" alt="Shipping Cost Optimization" class="hidden h-8 dark:block" />
			</a>
		</div>
		<ThemeToggle />
	</div>
</header>
