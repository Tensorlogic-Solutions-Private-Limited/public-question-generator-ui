<script>
	import {
		QuestionGenerationForm,
		AiResponse,
		QuestionEditor,
		QuestionDetailsPopup
	} from '$lib/components/qpg';
	import { LegacyDatatable, SkelDataTable } from '$lib';
	import Modal from './Modal.svelte';
	import DeleteQuestionModal from './DeleteQuestionModal.svelte';
	// import { questions } from '$lib/stores/qpgStore.js';
	import { get } from 'svelte/store';

	export let isLoading = false;
	export let questionStore;
	export let title = '';
	export let chatId = '';

	$: questionsArr = questionStore && $questionStore?.data ? $questionStore.data : [];
	$: isQuestionGenerated = questionsArr && questionsArr?.length ? true : false;
	let showEditModal = false;
	let questionToEdit = {};
	let showDeleteModal = false;
	let questionToDelete = null;
	let showQuestionDetails = false;
	let questionToView = null;

	async function fetchQuestionDetails(questionId) {
		try {
			const response = await fetch(`/apis/qpg/questions/${questionId}`);
			if (!response.ok) {
				throw new Error('Failed to fetch question details');
			}
			const questionData = await response.json();
			return {
				id: questionData.id,
				questionText: questionData.question,
				options: questionData.options,
				difficulty: questionData.difficulty,
				mark: questionData.mark,
				correctAnswer: questionData.correct_answer,
				tags: questionData.tags || [],
				cognitiveValue: questionData.bloom_level || '',
				learningOutcome: questionData.learning_outcome || [],
				type: questionData.type,
				topic: questionData.topic
			};
		} catch (error) {
			console.error('Error fetching question details:', error);
			return null;
		}
	}

	async function openEditModal(e) {
		const questionId = e.detail.id;
		const details = await fetchQuestionDetails(questionId);
		if (details) {
			questionToEdit = details;
			showEditModal = true;
		}
	}

	function transformQuestion(data) {
		const transformedData = {
			id: data.id, // temporary till apis are ready
			question: data.question,
			options: data.options,
			combinedOptions: data.options.map((opt) => `${opt.option}: ${opt.value}`).join(', '),
			type: data.type,
			topic: data.topic,
			mark: data.mark,
			difficulty: data.difficulty,
			correctAnswer: data.correct_answer,
			answerText: `Ans: ${data.correct_answer.option}) ${data.correct_answer.value}`
		};
		return transformedData;
	}

	function updateQuestion(id, qData) {
		const currentQuestions = questionsArr;
		if (currentQuestions.error) return;
		const questionIndex = currentQuestions?.findIndex((q) => q.id === id);

		const transformedQData = transformQuestion(qData);
		if (questionIndex !== -1) {
			const updatedQuestions = [...currentQuestions];
			updatedQuestions[questionIndex] = { ...transformedQData };
			questionStore.update((store) => ({ ...store, data: updatedQuestions }));
		}
	}

	function deleteQuestion(id) {
		const newQuestionArr = questionsArr.filter((q) => q.id !== id);
		questionStore.update((store) => ({ ...store, data: newQuestionArr }));
	}

	function handleUpdateQuestion(e) {
		const data = e.detail;
		updateQuestion(data.id, data);
	}

	function closeEditModal() {
		questionToEdit = {};
		showEditModal = false;
	}

	function handleDeleteQuestion(e) {
		questionToDelete = e.detail;

		showDeleteModal = true;
	}

	function confirmDelete() {
		if (questionToDelete) {
			deleteQuestion(questionToDelete.id);
			showDeleteModal = false;
			questionToDelete = null;
		}
	}

	function cancelDelete() {
		showDeleteModal = false;
		questionToDelete = null;
	}

	async function handleViewQuestion(e) {
		const questionId = e.detail.id;
		const details = await fetchQuestionDetails(questionId);
		if (details) {
			questionToView = details;
			showQuestionDetails = true;
		}
	}

	function closeQuestionDetails() {
		showQuestionDetails = false;
		questionToView = null;
	}
</script>

<div class="flex-grow flex items-center justify-center h-full w-full">
	{#if !isQuestionGenerated}
		<QuestionGenerationForm on:submit />
	{:else if questionsArr?.length > 0}
		<AiResponse
			{questionStore}
			questions={questionsArr}
			{isLoading}
			{title}
			{chatId}
			on:editQuestion={openEditModal}
			on:deleteQuestion={handleDeleteQuestion}
			on:viewQuestion={handleViewQuestion}
		/>

		<!-- modal shows only when edit button is clicked -->
		{#if showEditModal}
			<QuestionEditor
				isOpen={showEditModal}
				{closeEditModal}
				{questionToEdit}
				on:updateQuestion={handleUpdateQuestion}
			/>
		{/if}

		<!-- modal shows only when delete button is clicked -->
		<DeleteQuestionModal
			isOpen={showDeleteModal}
			question={questionToDelete}
			on:confirm={confirmDelete}
			on:cancel={cancelDelete}
		/>

		<!-- modal shows only when view button is clicked -->
		{#if showQuestionDetails}
			<QuestionDetailsPopup
				isOpen={showQuestionDetails}
				question={questionToView}
				closeModal={closeQuestionDetails}
			/>
		{/if}
	{/if}
</div>
