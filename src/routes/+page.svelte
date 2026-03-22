<script>
	import JsonLd from '$lib/components/JsonLd.svelte';
	import { base } from '$app/paths';

	const sections = [
		{
			title: 'Cost Modeling & Benchmarking',
			href: '/shipping-cost-fundamentals',
			description: 'Pricing mechanics, dimensional weight, zones, surcharges, and freight crossover points.'
		},
		{
			title: 'Carrier Strategy & Contracting',
			href: '/operational-optimization/contract-compliance-verification-billing-audit-steps/contract-compliance-billing-audit',
			description: 'Carrier contract compliance, billing audits, and negotiation leverage.'
		},
		{
			title: 'Fulfillment Model & 3PL Evaluation',
			href: '/fulfillment-model-3pl-evaluation/3pl-rfp-pricing-models-hidden-fees/warehouse-vs-3pl-break-even-model',
			description: 'Break-even models, RFP scoring, and warehouse-vs-3PL decision frameworks.'
		},
		{
			title: 'Service-level & Packaging Optimization',
			href: '/operational-optimization/packing-optimization-dimensional-packing-strategies/dimensional-weight-packaging-strategies',
			description: 'Dimensional weight strategies, algorithmic packing, and box optimization.'
		},
		{
			title: 'Network Design, Consolidation & Freight',
			href: '/shipping-cost-fundamentals/zone-based-pricing-zone-optimization',
			description: 'Zone-based pricing, zone-skipping, and distributed inventory network design.'
		},
		{
			title: 'Shipping Technology & Integrations',
			href: '/operational-optimization/wms-workflows-integrations-common-constraints/wms-workflows-integrations-routing-carrier-selection',
			description: 'WMS workflows, carrier routing, and data integration patterns.'
		},
		{
			title: 'Compliance, Hazmat & International Trade',
			href: '/fulfillment-3pl-context/onboarding-transition-exit-checklist/fulfillment-onboarding-exit-checklist',
			description: 'Onboarding checklists, contract clauses, and fulfillment compliance.'
		},
		{
			title: 'Operations, Automation & Returns',
			href: '/operational-optimization/seasonal-surge-playbook-cutover-checklist/seasonal-surge-playbook',
			description: 'Seasonal surge playbooks, capacity planning, and operational KPIs.'
		}
	];
</script>

<svelte:head>
	<title>Shipping Cost Optimization</title>
	<meta property="og:title" content="Shipping Cost Optimization" />
	<meta property="og:description" content="The comprehensive resource for ecommerce shipping economics, carrier strategy, fulfillment modeling, and cost reduction." />
</svelte:head>

<JsonLd type="organization" />

<h1>Shipping Cost Optimization</h1>
<p class="text-lg text-gray-600 dark:text-gray-400 mb-12 max-w-2xl !mt-2">
	The comprehensive resource for ecommerce shipping economics, carrier
	strategy, fulfillment modeling, and cost reduction.
</p>

<h2>Site Sections</h2>

<div class="grid gap-4 sm:grid-cols-2 not-prose">
	{#each sections as section}
		<a
			href="{base}{section.href}"
			class="group block rounded-lg border border-gray-200 dark:border-gray-800 p-5 transition-colors hover:border-blue-500 dark:hover:border-blue-400 hover:bg-gray-50 dark:hover:bg-gray-900/50 no-underline"
		>
			<h3 class="font-semibold text-base mb-1 text-gray-900 dark:text-gray-100 group-hover:text-blue-600 dark:group-hover:text-blue-400">
				{section.title}
			</h3>
			<p class="text-sm text-gray-500 dark:text-gray-400 m-0">
				{section.description}
			</p>
		</a>
	{/each}
</div>
