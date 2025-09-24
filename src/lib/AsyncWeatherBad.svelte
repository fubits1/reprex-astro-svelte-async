<script>

	let city = $state('Berlin')

	let result = $state()

	async function get_weather(city) {
		const search = await fetch(
			`https://nominatim.openstreetmap.org/search?q=${city}&format=json`
		).then((res) => res.json())

		const latitude = search[0].lat
		const longitude = search[0].lon

		const weather = await fetch(
			`https://api.open-meteo.com/v1/forecast?latitude=${latitude}&longitude=${longitude}&current=temperature_2m,wind_speed_10m`
		).then((res) => res.json())
		// return await req.json()
		result = weather
	}

	await get_weather(city)
</script>

<section>
	<svelte:boundary>
		{#snippet pending()}
			<p>snippet pending</p>
		{/snippet}

		<aside
			style="display: flex; gap: 1rem; justify-content: center; align-items: center;">
			<select bind:value={city} onchange={async () => await get_weather(city)}>
				<option value="Berlin">Berlin</option>
				<option value="Paris">Paris</option>
				<option value="London">London</option>
				<option value="New York">New York</option>
				<option value="Tokyo">Tokyo</option>
			</select>
			<p>$effect.pending(): {$effect.pending()}</p>
		</aside>

		<p class="weather">
			{#if result}
				<details><summary>JSON</summary>{JSON.stringify(result)}</details>
				<span>The current temperature in {city} is {result.current
					.temperature_2m}{result.current_units.temperature_2m}, with a wind
				speed of {result.current.wind_speed_10m}
				{result.current_units.wind_speed_10m}. 🚀</span>
			{:else}
				<span>no result yet</span>
			{/if}
		</p>
	</svelte:boundary>
</section>
