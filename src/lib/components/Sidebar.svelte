<script>
	import { page } from '$app/state';
	import { base } from '$app/paths';
	import { navigation } from '$lib/navigation.js';

	let { open = false, onClose } = $props();

	let expanded = $state({});

	function toggleSection(title) {
		expanded[title] = !expanded[title];
	}

	function isActive(href) {
		return page.url.pathname === base + href;
	}

	function hasActiveChild(item) {
		if (item.href && isActive(item.href)) return true;
		if (item.children) return item.children.some(hasActiveChild);
		return false;
	}
</script>

<!-- Mobile overlay -->
{#if open}
	<div
		class="fixed inset-0 z-40 bg-black/50 lg:hidden"
		onclick={onClose}
		onkeydown={(e) => e.key === 'Escape' && onClose()}
		role="button"
		tabindex="-1"
	></div>
{/if}

<aside
	class="fixed top-14 z-50 h-[calc(100vh-3.5rem)] w-72 shrink-0 overflow-y-auto border-r border-gray-200 dark:border-gray-800 bg-white dark:bg-[#111] transition-transform lg:sticky lg:translate-x-0 {open ? 'translate-x-0' : '-translate-x-full'}"
>
	<nav class="p-4 text-sm">
		{#each navigation as section}
			<div class="mb-4">
				<button
					class="flex w-full items-center justify-between py-1.5 font-semibold text-gray-900 dark:text-gray-100 hover:text-blue-600 dark:hover:text-blue-400"
					onclick={() => toggleSection(section.title)}
				>
					{section.title}
					<svg
						class="h-4 w-4 transition-transform {expanded[section.title] || hasActiveChild(section) ? 'rotate-90' : ''}"
						fill="none" stroke="currentColor" viewBox="0 0 24 24"
					>
						<path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
					</svg>
				</button>

				{#if expanded[section.title] || hasActiveChild(section)}
					<div class="ml-2 mt-1 border-l border-gray-200 dark:border-gray-700 pl-3">
						{#each section.children as child}
							{#if child.href}
								<a
									href="{base}{child.href}"
									class="block py-1.5 transition-colors {isActive(child.href) ? 'text-blue-600 dark:text-blue-400 font-medium' : 'text-gray-600 dark:text-gray-400 hover:text-gray-900 dark:hover:text-gray-200'}"
									onclick={onClose}
								>
									{child.title}
								</a>
							{:else if child.children}
								<div class="mt-1 mb-2">
									<span class="block py-1 text-xs font-semibold uppercase tracking-wider text-gray-400 dark:text-gray-500">{child.title}</span>
									{#each child.children as leaf}
										<a
											href="{base}{leaf.href}"
											class="block py-1.5 pl-2 transition-colors {isActive(leaf.href) ? 'text-blue-600 dark:text-blue-400 font-medium' : 'text-gray-600 dark:text-gray-400 hover:text-gray-900 dark:hover:text-gray-200'}"
											onclick={onClose}
										>
											{leaf.title}
										</a>
									{/each}
								</div>
							{/if}
						{/each}
					</div>
				{/if}
			</div>
		{/each}
	</nav>
</aside>
