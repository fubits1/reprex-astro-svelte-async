<script>
	let a = $state(1)
	let b = $state(2)

	async function add(a, b) {
		await new Promise((f) => setTimeout(f, 1000))
		return a + b
	}
</script>

<section>
	<svelte:boundary>
		{#snippet pending()}
			<p>snippet pending</p>
		{/snippet}
		<div class="flex">
			<input type="number" bind:value={a} />
			<input type="number" bind:value={b} />
		</div>

		<p>{a} + {b} = {await add(a, b)}</p>

		{#if $effect.pending()}
			<p>update pending: {$effect.pending()}</p>
		{/if}
	</svelte:boundary>
</section>

<style>
	section {
		padding: 1rem;
		width: 100%;
		margin: 0 auto;
		outline: 2px dashed darkred;
		border-radius: 0.5rem;

		& .flex {
			display: flex;
			gap: 1rem;

			& input {
				width: 6ch;
			}
		}
	}
</style>
