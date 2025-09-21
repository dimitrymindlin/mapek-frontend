<script lang="ts">
    import {createEventDispatcher} from 'svelte';
    import {derived, writable, get} from 'svelte/store';
    import {Step, Stepper} from "@skeletonlabs/skeleton";
    import {base} from "$app/paths";
    import QuestionButton from '$lib/components/QuestionButton.svelte';
    import SubmitButton from "$lib/components/SubmitButton.svelte";
    import type {TFeatureQuestion, TGeneralQuestion} from '$lib/types';

    type RankingEventDetail = void;

    const dispatch = createEventDispatcher<{ confirm: RankingEventDetail }>();

    export let user_id: string;
    export let feature_questions: TFeatureQuestion[];
    export let general_questions: TGeneralQuestion[];
    export let study_group: string;

    const formattedGeneralQuestions: TGeneralQuestion[] = general_questions.map(question => ({
        ...question,
        question: question.question.replace('[current prediction]', 'the current prediction')
    }));

    const formattedFeatureQuestions: TFeatureQuestion[] = feature_questions.map(question => ({
        ...question,
        question: question.question.replace('[feature selection]', 'this feature')
    }));

    const ttm_questions = [...formattedGeneralQuestions, ...formattedFeatureQuestions];

    let selectedValues: string[] = [];

    async function onComplete() {
        const generalSelected = get(selectedGeneralValues);
        const featureSelected = get(selectedFeatureValues);
        selectedValues = study_group === 'interactive'
            ? [...generalSelected, ...featureSelected]
            : [...generalSelected];

        // Cut off selected values at totalItemsLength
        selectedValues = selectedValues.slice(0, totalItemsLength);

        // Check if all questions are by checking if empty strings are present
        if (selectedValues.includes('')) {
            alert('Please rank all questions before continuing.');
            return;
        }

        // Save questions ranking
        await fetch(`${base}/api/exit/questionnaire`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({
                user_id: user_id,
                questions: ttm_questions,
                answers: selectedValues,
                questionnaire_name: 'question_ranking'
            })
        });
        dispatch('confirm');
    }

    // Assuming you know the length of questions arrays beforehand or they are dynamically provided
    const generalQuestionsLength = formattedGeneralQuestions.length;
    const featureQuestionsLength = formattedFeatureQuestions.length;
    const staticExplanationLabels = [
        '1. Attribute ranking',
        '2. Possible alternative scenarios',
        '3. Decision rules for similar people',
        '4. What would happen if individual attributes were changed?',
        '5. Attribute ranges and frequencies'];

    const chatExplanationLabels = [
        '1. Visualisation of attribute influences',
        '2. Top 3 impacting attributes',
        '3. Least 3 impacting attributes',
        '4. Attribute changes that lead to a model prediction change',
        '5. Attributes that most definitely predict current outcome',
        '6. If change of individual attribute can change model prediction',
        '7. Attribute ranges and frequencies',
    ];

    const explanationsOrQuestions: Array<TGeneralQuestion | TFeatureQuestion | string> =
        study_group === 'interactive'
            ? ttm_questions
            : study_group === 'static'
                ? staticExplanationLabels
                : chatExplanationLabels;

    const totalItemsLength = explanationsOrQuestions.length;

    const generalStoreLength = study_group === 'interactive' ? generalQuestionsLength : totalItemsLength;
    const featureStoreLength = study_group === 'interactive' ? featureQuestionsLength : 0;

    const selectedGeneralValues = writable<string[]>(Array(generalStoreLength).fill(''));
    const selectedFeatureValues = writable<string[]>(Array(featureStoreLength).fill(''));

    // Create a derived store to calculate disabled options based on selections in both question types
    const disabledOptions = derived(
        [selectedGeneralValues, selectedFeatureValues],
        ([$selectedGeneralValues, $selectedFeatureValues]) => {
            const disabled = [...$selectedGeneralValues, ...$selectedFeatureValues].filter((val) => val !== '');
            return disabled;
        }
    );
</script>

<div class="overlay">
    <div class="popup">
        <Stepper stepTerm="Step">
            {#if study_group === 'interactive'}
                <Step>
                    <h1 class="center-text text-xl">Please <b>rank the questions</b> based on their usefulness, where
                        <b>1 is the
                            most useful</b> question. <br> (<b>Usefull</b> as in helpful to understand the model's
                        decision process.)</h1>
                    <!-- General Questions -->
                    <div class="flex flex-col my-[5px]">
                        <h2>General Questions</h2>
                        {#each formattedGeneralQuestions as question, index}
                            <div class="flex my-[5px]">
                                <select bind:value={$selectedGeneralValues[index]} class="select-margin">
                                    <option value="">Select a rank</option>
                                    {#each Array(totalItemsLength).fill(0).map((_, i) => i + 1) as rank}
                                        <option value={String(rank)} disabled={$disabledOptions.includes(String(rank))}>
                                            {rank}
                                        </option>
                                    {/each}
                                </select>
                                <QuestionButton
                                        type="general"
                                        question={question.question}
                                        questionId={question.question_id}
                                        isActive={false}
                                />
                            </div>
                        {/each}
                    </div>

                    <!-- Feature Questions -->
                    <div class="flex flex-col my-[5px]">
                        <h2>Attribute Related Questions</h2>
                        {#each formattedFeatureQuestions as question, index}
                            <div class="flex my-[5px]">
                                <select bind:value={$selectedFeatureValues[index]} class="select-margin">
                                    <option value="">Select a rank</option>
                                    {#each Array(totalItemsLength).fill(0).map((_, i) => i + 1) as rank}
                                        <option value={String(rank)} disabled={$disabledOptions.includes(String(rank))}>
                                            {rank}
                                        </option>
                                    {/each}
                                </select>
                                <QuestionButton
                                        type="feature"
                                        question={question.question}
                                        questionId={question.question_id}
                                        featureOptions={[]}
                                        isActive={false}
                                />
                            </div>
                        {/each}
                    </div>
                    <div class="button-container">
                        <SubmitButton next={onComplete} label="Submit" customStyle="padding: 15px; margin-top: 10px;"/>
                    </div>
                </Step>
            {:else if study_group === 'chat'}
                <Step>
                    <h1 class="center-text text-xl">Please <b>rank the explanations</b> based on their usefulness,
                        where <b>1 is the most useful</b> explanation. <br> (<b>Useful</b> as in helpful to understand
                        the
                        model's decision process.) <br> If you did <b>not receive</b> one of the explanations, mark them
                        as -1. <br>
                        You can see how the explanations looked like in the chat in the <b>image on the bottom of the
                            page</b>.</h1>
                    <!-- Adjusted Ranking UI for chat explanations -->
                    <div class="flex flex-col my-[5px]">
                        {#each explanationsOrQuestions as item, index}
                            <div class="flex my-[5px]">
                                <select bind:value={$selectedGeneralValues[index]} class="select-margin">
                                    <option value="">Select a rank</option>
                                    {#each [-1, ...Array(totalItemsLength).fill(0).map((_, i) => i + 1)] as rank}
                                        <option value={String(rank)} disabled={rank !== -1 && $disabledOptions.includes(String(rank))}>
                                            {rank}
                                        </option>
                                    {/each}
                                </select>
                                <span>{item}</span>
                            </div>
                        {/each}
                    </div>
                    <p>You can see a screenshot of all possible explanations below:</p>
                    <img src="{base}/ChatExplanationsImage.png" alt="Chat Explanations Image">
                    <div class="button-container">
                        <SubmitButton next={onComplete} label="Submit" customStyle="padding: 15px; margin-top: 10px;"/>
                    </div>
                </Step>
            {:else}
                <Step>
                    <h1 class="center-text text-xl">Please <b>rank the explanations</b> based on their usefulness, where
                        <b>1 is the
                            most useful</b> question. <br> (<b>Usefull</b> as in helpful to understand the model's
                        decision process.)</h1>
                    <!-- Adjusted Ranking UI for static explanations -->
                    <div class="flex flex-col my-[5px]">
                        {#each explanationsOrQuestions as item, index}
                            <div class="flex my-[5px]">
                                <select bind:value={$selectedGeneralValues[index]} class="select-margin">
                                    <option value="">Select a rank</option>
                                    {#each Array(totalItemsLength).fill(0).map((_, i) => i + 1) as rank}
                                        <option value={String(rank)} disabled={$disabledOptions.includes(String(rank))}>
                                            {rank}
                                        </option>
                                    {/each}
                                </select>
                                <span>{item}</span>
                                <!-- For explanations, item is a label; for questions, it might need adjustment -->
                            </div>
                        {/each}
                    </div>
                    <p>You can see a screenshot of the explanations to remember how they looked like here:</p>
                    <img src="{base}/StaticReportImage.png" alt="Static Report Image">
                    <div class="button-container">
                        <SubmitButton next={onComplete} label="Submit" customStyle="padding: 15px; margin-top: 10px;"/>
                    </div>
                </Step>
            {/if}
        </Stepper>
    </div>
</div>

<style>
    .overlay {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background-color: rgba(0, 0, 0, 0.5);
        display: flex;
        justify-content: center;
        align-items: center;
        z-index: 9999;
    }

    .popup {
        position: relative;
        width: 80%;
        height: 80%;
        background-color: white;
        border-radius: 10px;
        padding: 40px;
        box-sizing: border-box;
        overflow: auto;
    }

    .flex {
        display: flex;
        justify-content: flex-start;
        margin-bottom: 20px; /* adjust this value to create more space between the rows */
    }

    /* Style the selection field like tailwind */
    select {
        @apply rounded-lg bg-[whitesmoke] cursor-pointer mx-0 my-[5px] px-5 py-3.5 border-2;
    }

    .select-margin {
        margin-right: 20px; /* adjust this value to create more space */
        padding-right: 35px;
    }

    .button-container {
        display: flex;
        justify-content: flex-end;
        margin-top: 1em;
    }
</style>
