<script>
	import '../app.css';
	import Navbar from '$lib/components/Navbar.svelte';
	import Sidebar from '$lib/components/Sidebar.svelte';
	import Footer from '$lib/components/Footer.svelte';

	let { children } = $props();
	let sidebarOpen = $state(false);
</script>

<svelte:head>
	<meta name="description" content="The comprehensive resource for ecommerce shipping economics, carrier strategy, fulfillment modeling, and cost reduction." />
	<meta property="og:type" content="website" />
	<meta property="og:site_name" content="Shipping Cost Optimization" />
	<meta name="twitter:card" content="summary_large_image" />
</svelte:head>

<div class="min-h-screen flex flex-col">
	<Navbar onToggleSidebar={() => sidebarOpen = !sidebarOpen} />

	<div class="mx-auto flex w-full max-w-screen-2xl flex-1">
		<Sidebar open={sidebarOpen} onClose={() => sidebarOpen = false} />

		<main class="flex-1 min-w-0">
			<div class="mx-auto max-w-4xl px-6 py-8">
				<div class="prose">
					{@render children()}
				</div>
			</div>
			<Footer />
		</main>
	</div>
</div>
