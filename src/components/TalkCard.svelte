<script>
	let {
		thumbnailUrl,
		thumbnailAlt,
		tag,
		title,
		description,
		slideUrl = "",
		videoUrl = ""
	} = $props();

	const linkBase =
		"inline-flex items-center min-h-[44px] mt-3 py-2 px-4 rounded text-md focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-600 focus-visible:ring-offset-2 focus-visible:ring-offset-gray-200";
</script>

<div class="xl:w-1/4 md:w-1/2 p-4 flex">
	<div class="bg-gray-200 p-6 rounded-lg flex flex-col w-full">
		<img
			class="aspect-square rounded w-full object-cover object-center mb-6"
			src={thumbnailUrl}
			alt={thumbnailAlt}
		/>
		<h3 class="tracking-widest text-indigo-500 text-xs font-medium title-font">
			{tag}
		</h3>
		<h2 class="text-lg text-gray-900 font-medium title-font mb-4">
			{title}
		</h2>
		<p class="leading-relaxed text-base flex-grow">
			{description}
		</p>
		{#if slideUrl || videoUrl}
			<div class="flex flex-wrap justify-end gap-2">
				{#if slideUrl}
					<a
						href={slideUrl}
						target="_blank"
						rel="noopener noreferrer"
						aria-label="View slides: {title}"
						class="{linkBase} {videoUrl
							? 'text-gray-900 border border-gray-900 hover:bg-gray-900 hover:text-white'
							: 'text-black bg-yellow-400 hover:bg-indigo-600 hover:text-white'}"
					>
						View slides
					</a>
				{/if}
				{#if videoUrl}
					<a
						href={videoUrl}
						target="_blank"
						rel="noopener noreferrer"
						aria-label="Watch recording: {title}"
						class="{linkBase} text-black bg-yellow-400 hover:bg-indigo-600 hover:text-white"
					>
						Watch recording
					</a>
				{/if}
			</div>
		{/if}
	</div>
</div>
