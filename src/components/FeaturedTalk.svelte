<script>
	/**
	 * FeaturedTalk — an editorial "feature" section for one highlighted talk.
	 *
	 * PROP CONTRACT (everything is a prop; this component imports no data):
	 *   title       {string}  required — talk title. Rendered as the <h2> anchor.
	 *   event       {string}  required — event name + venue, one line of prose.
	 *                                    e.g. "LOGICODIX 2026 Seminar — Gedung E1,
	 *                                    Fakultas Teknik, Universitas Negeri Surabaya"
	 *   date        {string}  required — ISO 8601 DATE STRING, e.g. "2026-11-29".
	 *                                    *** NOT pre-formatted. *** This component
	 *                                    parses it with date-fns parseISO() and
	 *                                    renders format(..., "MMMM d, yyyy"), and
	 *                                    also emits it raw into <time datetime="">.
	 *                                    Pass "2026-11-29", never "Nov 29, 2026".
	 *   description {string}  required — short blurb, 1–3 sentences.
	 *   image       {string}  required — poster src, root-relative (e.g. "/talks/foo.webp").
	 *   imageAlt    {string}  required — real descriptive alt text. Used verbatim;
	 *                                    nothing is hardcoded here. Describe the poster
	 *                                    content, don't repeat the title.
	 *   imageWidth  {number}  required — poster intrinsic width in px.
	 *   imageHeight {number}  required — poster intrinsic height in px.
	 *                                    width/height + h-auto reserve the box and
	 *                                    prevent layout shift. The poster is rendered
	 *                                    UNCROPPED (no object-cover, no fixed aspect
	 *                                    ratio) because its bottom third carries a QR
	 *                                    code and registration text — any crop would
	 *                                    destroy information. Its natural ratio drives
	 *                                    the box height.
	 *   slidesUrl   {string}  OPTIONAL  — if falsy, no link element is rendered at all.
	 *
	 * LAYOUT NOTE: the poster/text split is driven by flex-wrap + a fixed poster width
	 * and a min-width on the text column, NOT by viewport breakpoints. That makes the
	 * component adapt to whatever CONTAINER it is dropped into (narrow homepage rail vs
	 * full-width), which viewport media queries cannot do in Tailwind 2.
	 *
	 * STYLING NOTE: this project is on Tailwind 2.2.19, where the `zinc` palette and the
	 * `dark:` variant are not generated. Colour classes are therefore paired as
	 * `text-zinc-700 text-gray-700` — the same trick already used in BlogList.svelte —
	 * so the component renders correctly today and inherits the repo's intended zinc/dark
	 * design language the moment Tailwind is upgraded.
	 */
	import { format, parseISO } from "date-fns";

	let {
		title,
		event,
		date,
		description,
		image,
		imageAlt,
		imageWidth,
		imageHeight,
		slidesUrl
	} = $props();

	const formattedDate = $derived(format(parseISO(date), "MMMM d, yyyy"));
</script>

<section
	aria-label="Featured talk"
	class="rounded-2xl border border-zinc-100 border-gray-200 bg-zinc-50 bg-gray-50 p-6 dark:border-zinc-700/40 dark:bg-zinc-800/50"
>
	<p
		class="flex items-center gap-3 text-xs font-semibold uppercase tracking-widest text-zinc-500 text-gray-500 dark:text-zinc-400"
	>
		<span>Featured Talk</span>
		<span
			aria-hidden="true"
			class="h-px flex-1 bg-zinc-200 bg-gray-200 dark:bg-zinc-700"
		></span>
	</p>

	<div class="mt-6 flex flex-wrap items-center gap-x-8 gap-y-6">
		<img
			class="w-72 max-w-full h-auto flex-shrink-0 rounded-xl border border-zinc-200 border-gray-200 shadow-sm dark:border-zinc-700/40"
			src={image}
			alt={imageAlt}
			width={imageWidth}
			height={imageHeight}
			loading="lazy"
			decoding="async"
		/>

		<div class="flex-1 min-w-[15rem] max-w-prose">
			<h2
				class="text-xl font-semibold leading-snug tracking-tight text-zinc-900 text-gray-900 dark:text-zinc-100"
			>
				{title}
			</h2>

			<dl class="mt-3 space-y-1">
				<dt class="sr-only">Event</dt>
				<dd
					class="text-sm font-medium text-zinc-700 text-gray-700 dark:text-zinc-300"
				>
					{event}
				</dd>
				<dt class="sr-only">Date</dt>
				<dd class="text-xs text-zinc-500 text-gray-500 dark:text-zinc-400">
					<time datetime={date}>{formattedDate}</time>
				</dd>
			</dl>

			<p
				class="mt-4 text-sm leading-relaxed text-zinc-700 text-gray-600 dark:text-zinc-300"
			>
				{description}
			</p>

			{#if slidesUrl}
				<a
					href={slidesUrl}
					target="_blank"
					rel="noopener noreferrer"
					class="group mt-6 inline-flex items-center rounded text-sm font-medium text-indigo-600 transition-colors hover:text-indigo-800 focus:outline-none focus-visible:ring-2 focus-visible:ring-indigo-600 focus-visible:ring-offset-2 dark:text-indigo-400 dark:hover:text-indigo-300"
				>
					View the slide deck<span class="sr-only">
						for “{title}” (opens in a new tab)</span
					>
					<svg
						viewBox="0 0 16 16"
						fill="none"
						aria-hidden="true"
						class="ml-1 h-4 w-4 transform stroke-current transition-transform group-hover:translate-x-0.5"
					>
						<path
							d="M6.75 5.75 9.25 8l-2.5 2.25"
							stroke-width="1.5"
							stroke-linecap="round"
							stroke-linejoin="round"
						/>
					</svg>
				</a>
			{/if}
		</div>
	</div>
</section>
