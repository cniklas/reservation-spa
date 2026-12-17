<script setup lang="ts">
import { ref, useTemplateRef, watch } from 'vue'
import { refDebounced } from '@vueuse/core'
import icons from '@/assets/icons.svg?url&no-inline'

const emit = defineEmits<{
	update: [input: string]
}>()

const searchEl = useTemplateRef<HTMLDivElement>('searchEl')
const inputEl = useTemplateRef('inputEl')
const search = ref('')
const resetSearch = () => {
	search.value = ''
	searchEl.value!.focus()
	/**
	 * if we'd use `@keyup.enter="…blur()"` on the input element instead of `@keydown.enter="…blur()"` it would go like this:
	 * - reset button is triggered by the enter key and fires the 'resetSearch' method
	 * - input element receives focus
	 * - input element receives the keyup event from step 1 and fires the blur method
	 * - input element loses focus
	 */
}

const searchDebounced = refDebounced(search, 240)
watch(searchDebounced, val => {
	emit('update', val)
})
</script>

<template>
	<div class="border-b-1.5 sticky top-0 z-10 border-b-black bg-[--white] py-3">
		<search ref="searchEl" class="search container outline-transparent" tabindex="-1">
			<label class="sr-only" for="search">Suchen</label>
			<div class="relative max-w-56">
				<input
					ref="inputEl"
					v-model.trim="search"
					type="search"
					class="rounded-4.5 placeholder:c-[--slate] h-9 w-full pr-9 pl-8"
					id="search"
					autocorrect="off"
					autocomplete="off"
					enterkeyhint="search"
					placeholder="Suchen"
					data-test-search-input
					@keyup.esc="resetSearch"
					@keydown.enter="inputEl!.blur()"
				/>
				<svg
					class="pointer-events-none absolute top-1/2 left-2 -translate-y-1/2"
					width="20"
					height="20"
					aria-hidden="true"
				>
					<use :href="`${icons}#search`" />
				</svg>
				<button
					v-show="search.length"
					type="button"
					class="close-button"
					aria-label="Suche zurücksetzen"
					data-test-search-button
					@click="resetSearch"
				>
					<svg class="close-icon" width="14" height="14" aria-hidden="true"><use :href="`${icons}#plus`" /></svg>
				</button>
			</div>
		</search>
	</div>
</template>

<style>
.search .close-button {
	position: absolute;
	right: 0.25rem;
	top: 50%;
	height: 1.75rem;
	translate: 0 -50%;
}
</style>
