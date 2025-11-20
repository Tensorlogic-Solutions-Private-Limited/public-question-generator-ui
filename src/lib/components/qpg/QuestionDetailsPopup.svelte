<script>
	import Modal from './Modal.svelte';
	import QuestionOption from './QuestionOption.svelte';
	import { createEventDispatcher } from 'svelte';

	const dispatch = createEventDispatcher();

	export let isOpen = false;
	export let closeModal = () => {};
	export let question = {
		id: '',
		topic: '',
		question: '',
		options: [],
		correctAnswer: {},
		difficulty: '',
		tags: [],
		learningOutcome: [],
		bloom_level: ''
	};

	const {
		id,
		topic,
		questionText,
		options,
		correctAnswer,
		difficulty,
		tags,
		learningOutcome,
		bloom_level
	} = question;

    $: console.log('question in details ', question)
</script>

<Modal {isOpen} title="Question Details" {closeModal}>
	<div class="bg-white max-w-5xl mx-auto">
		<div class="grid grid-cols-12 gap-4">
			<!-- Question and options section -->
			<div class="col-span-6 pr-4">
				<!-- Question -->
				<div class="mb-6">
					<h3 class="font-medium mb-2">Question:</h3>
					<p class="text-gray-800">{questionText}</p>
				</div>

				<!-- Options -->
				<div class="mb-6">
					<h3 class="font-medium mb-2">Options:</h3>
					<ul class="space-y-2">
						{#each options as choice}
                        
							<QuestionOption {correctAnswer} option={choice} readonly />
							
						{/each}
					</ul>
				</div>

			
				<div class="mt-6">
					<h3 class="font-medium mb-2">Learning Outcome:</h3>
					<p class="text-gray-700">
						{learningOutcome && learningOutcome.length > 0 ? learningOutcome.join(', ') : 'N/A'}
					</p>
				</div>
			</div>

			<div class="p-6 border-l border-gray-200 col-span-6">
				<div class="mb-6">
					<label for="difficulty" class="block text-sm font-medium text-gray-700 mb-1"
						>Difficulty: {difficulty || 'N/A'}</label
					>
				</div>

				<div class="mb-6">
					<label for="tags" class="block text-sm font-medium text-gray-700 mb-1">Tags:</label>
					<div class="flex flex-wrap gap-2 mb-2">
						{#each tags as tag}
							<div
								class="inline-flex items-center px-2.5 py-0.5 rounded-md text-sm font-medium bg-gray-100 text-gray-800"
							>
								{tag}
							</div>
						{/each}
					</div>
				</div>

				<div class="mb-6">
					<span class="block text-sm font-medium text-gray-700 mb-2">Cognitive value</span>
					<div class="flex items-center gap-4 flex-wrap">
						<label class="inline-flex items-center">
							<input
								type="radio"
								class="form-radio h-4 w-4 text-blue-600 border-gray-300 focus:ring-blue-500"
								name="cognitive-value"
								value="Knowledge"
								disabled
								checked={bloom_level === 'Knowledge'}
							/>
							<span class="ml-2 text-sm text-gray-700">Knowledge</span>
						</label>
						<label class="inline-flex items-center">
							<input
								type="radio"
								class="form-radio h-4 w-4 text-blue-600 border-gray-300 focus:ring-blue-500"
								name="cognitive-value"
								value="Application"
								disabled
								checked={bloom_level === 'Application'}
							/>
							<span class="ml-2 text-sm text-gray-700">Application</span>
						</label>
						<label class="inline-flex items-center">
							<input
								type="radio"
								class="form-radio h-4 w-4 text-blue-600 border-gray-300 focus:ring-blue-500"
								name="cognitive-value"
								value="Understanding"
								disabled
								checked={bloom_level === 'Understanding'}
							/>
							<span class="ml-2 text-sm text-gray-700">Understanding</span>
						</label>
					</div>
				</div>
			</div>
		</div>
	</div>

	<!-- Footer -->
	<div class="flex justify-end p-6 border-t border-gray-200 bg-gray-50" slot="action-buttons">
		<button
			class="px-4 py-2 text-sm font-medium text-gray-700 bg-white border border-gray-300 rounded-md shadow-sm hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-offset-2 focus:ring-blue-500"
			on:click={closeModal}
		>
			Close
		</button>
	</div>
</Modal>
