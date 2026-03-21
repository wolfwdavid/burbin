<script>
	/** @type {'organization' | 'article'} */
	let { type = 'organization', title = '', description = '', datePublished = '', dateModified = '', author = '' } = $props();

	function getOrgData() {
		return JSON.stringify({
			'@context': 'https://schema.org',
			'@type': 'Organization',
			name: 'Shipping Cost Optimization',
			url: 'https://shippingcostoptimization.com',
			logo: 'https://shippingcostoptimization.com/branding/logo.svg'
		});
	}

	function getArticleData() {
		return JSON.stringify({
			'@context': 'https://schema.org',
			'@type': 'Article',
			headline: title,
			description,
			datePublished,
			dateModified: dateModified || datePublished,
			author: author ? { '@type': 'Person', name: author } : undefined,
			publisher: {
				'@type': 'Organization',
				name: 'Shipping Cost Optimization',
				logo: {
					'@type': 'ImageObject',
					url: 'https://shippingcostoptimization.com/branding/logo.svg'
				}
			}
		});
	}
</script>

<svelte:head>
	{#if type === 'organization'}
		{@html `<script type="application/ld+json">${getOrgData()}</script>`}
	{:else}
		{@html `<script type="application/ld+json">${getArticleData()}</script>`}
	{/if}
</svelte:head>
