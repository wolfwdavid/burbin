<script>
	/** @type {'info' | 'warning' | 'error'} */
	let { type = 'info', children } = $props();

	const styles = {
		info: 'border-blue-500 bg-blue-50 dark:bg-blue-950/30 text-blue-900 dark:text-blue-200',
		warning: 'border-amber-500 bg-amber-50 dark:bg-amber-950/30 text-amber-900 dark:text-amber-200',
		error: 'border-red-500 bg-red-50 dark:bg-red-950/30 text-red-900 dark:text-red-200'
	};

	const icons = {
		info: 'ℹ',
		warning: '⚠',
		error: '✕'
	};
</script>

<div class="callout my-4 rounded-lg border-l-4 p-4 {styles[type]}">
	<div class="flex gap-3">
		<span class="mt-0.5 text-lg leading-none">{icons[type]}</span>
		<div class="callout-content flex-1 text-sm [&>p]:mb-2 [&>p:last-child]:mb-0">
			{@render children()}
		</div>
	</div>
</div>
