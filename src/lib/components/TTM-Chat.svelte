<script lang="ts">
    import type {TChatMessage} from '$lib/types';
    import {afterUpdate, beforeUpdate} from 'svelte';
    import Header from './Header.svelte';
    import Message from './Message.svelte';
    import ProgressMessage from './ProgressMessage.svelte';
    import {createEventDispatcher} from 'svelte';
    import SubmitButton from "$lib/components/SubmitButton.svelte";
    import backend from '$lib/backend';
    import {getDatasetConfig} from '$lib/dataset-configs';
    import {env} from '$env/dynamic/public';

    export let messages: TChatMessage[] = [];
    let element: HTMLElement;
    let inputMessage = '';
    export let user_input = true;
    export let study_group = '';
    export let user_id = '';
    export let dataset: string = env.PUBLIC_DATASET_NAME || 'adult';
    let isWaitingForResponse = false;

    $: datasetConfig = getDatasetConfig(dataset);
    $: chatSuggestions = datasetConfig.chatSuggestions;


    // Filter suggestions based on the input text
    $: filteredSuggestions = inputMessage.trim()
        ? chatSuggestions.filter(s => s.toLowerCase().includes(inputMessage.toLowerCase()))
        : [];

    let autoscroll = false;

    const dispatch = createEventDispatcher();

    // Watch for changes in inputMessage to toggle hasText
    $: hasText = inputMessage.trim().length > 0;


    function forwardFeedback(event: CustomEvent) {
        dispatch('feedbackButtonClick', event.detail);
    }

    function handleKeydown(event: KeyboardEvent) {
        if (event.key === 'Enter') {
            event.preventDefault(); // Stop the form from submitting
            sendMessage();
        }
    }

    function sendMessage() {
        const trimmed = inputMessage.trim();
        if (trimmed === '') {
            return;
        }
        const userInput = trimmed;

        // Render user message immediately for responsiveness
        const userMessage: TChatMessage = {
            id: Date.now(),
            text: userInput,
            isUser: true,
            feedback: false
        };
        messages = [...messages, userMessage];

        isWaitingForResponse = true;
        dispatch('submit', {message: userInput});
        inputMessage = '';

        void fetchAssistantResponse(userInput);
    }

    async function next(e: any) {
        e.preventDefault();
        dispatch('next', null);
    }

    function selectSuggestion(suggestion: string) {
        inputMessage = suggestion;
        sendMessage();
    }

    async function fetchAssistantResponse(userInput: string) {
        try {
            const response = await backend.xai(user_id).get_user_message_response(userInput);
            const data = await response.json();

            const aiMessage: TChatMessage = {
                id: Date.now() + 1,
                text: data.text,
                isUser: false,
                feedback: data.feedback !== false,
                followup: data.followup || [],
                reasoning: data.reasoning || '',
                question_id: data.question_id,
                feature_id: data.feature_id,
                isStreaming: false
            };

            messages = [...messages, aiMessage];
            dispatch('streamComplete', {
                message: userInput,
                response: aiMessage
            });
        } catch (error) {
            console.error('Non-streaming API error:', error);
            const errorMessage: TChatMessage = {
                id: Date.now() + 1,
                text: 'Sorry, an error occurred while processing your request.',
                isUser: false,
                feedback: false
            };
            messages = [...messages, errorMessage];
        } finally {
            isWaitingForResponse = false;
        }
    }

    beforeUpdate(() => {
        if (element) {
            const scrollableDistance = element.scrollHeight - element.offsetHeight;
            autoscroll = element.scrollTop > scrollableDistance - 20;
        }
    });

    afterUpdate(() => {
        if (autoscroll) {
            element.scrollTo(0, element.scrollHeight);
        }
    });

    $: if (isWaitingForResponse && messages?.length) {
        const lastMessage = messages[messages.length - 1];
        if (!lastMessage?.isUser && !lastMessage?.isStreaming) {
            isWaitingForResponse = false;
        }
    }
</script>

<div
        class="ttm flex h-full"
>
    <Header>Chatbot</Header>
    <main
            bind:this={element}
            class="flex-1 overflow-y-auto h-full p-3"
    >
        {#each messages as message}
            <Message {message} on:feedbackButtonClick={forwardFeedback} on:questionClick={(e) => dispatch('questionClick', e.detail)}/>
        {/each}
        <!-- Show progress message if we are waiting for a response from the backend -->
        {#if isWaitingForResponse}
        <!-- Show progress message if the last message is from the user and no AI response yet -->
        {#if messages.length && messages[messages.length - 1].isUser}
            <ProgressMessage/>
        {/if}
        {/if}
    </main>

    {#if user_input}
        <!-- Left-aligned notice above the chat field -->
        <div class="notice">
            <p><b>Do Not Provide Personal Information</b>: Your messages go to OpenAI. Don't share personal data.</p>
        </div>

        <div class="input-container">
            <div class="input-wrapper">
                {#if filteredSuggestions.length > 0}
                    <ul class="suggestions">
                        {#each filteredSuggestions as suggestion}
                            <button class="suggestion-item" on:click={() => selectSuggestion(suggestion)}>{suggestion}</button>
                        {/each}
                    </ul>
                {/if}
                <input
                    type="text"
                    bind:value={inputMessage}
                    placeholder="Start typing to get question suggestion or ask your own question..."
                    on:keydown={handleKeydown}
                />
            </div>

            <!-- Show send button (default) -->
            {#if hasText}
                <button
                    type="button"
                    class="send-button"
                    on:click={sendMessage}
                    title="Send message"
                >
                    <i class="fas fa-paper-plane"></i>
                </button>
            {/if}

            {#if study_group === 'chat'}
                <div class="vertical-divider"></div>
                <SubmitButton next={next} label="Proceed"/>
            {/if}
        </div>
    {/if}
</div>


<style lang="postcss">
    .ttm {
        flex-flow: column wrap;
        background: var(--ttm-bg);
        min-height: 97vh;
        max-height: 97vh;
    }

    .notice {
        text-align: left;
        font-size: 0.8rem;
        padding-left: 13px;
        margin-bottom: 8px;
        color: var(--ttm-text-color);
    }

    .input-container {
        display: flex;
        justify-content: space-between;
        padding: 10px;
    }

    .input-wrapper {
        position: relative;
        flex-grow: 1;
    }

    .input-container input {
        width: 100%;
        margin-right: 10px;
    }

    .input-container button {
        @apply rounded-lg cursor-pointer px-8 py-2.5 border-2;
        margin-right: 10px;
    }

    /* Suggestions dropdown styling - positioned above the input field */
    .suggestions {
        list-style: none;
        margin: 0;
        padding: 0;
        border: 1px solid #ccc;
        border-bottom: none;
        background: #fff;
        position: absolute;
        bottom: calc(100% + 4px);
        left: 0;
        width: 100%;
        z-index: 10;
        max-height: 150px;
        overflow-y: auto;
    }

    .suggestion-item {
        display: block;
        width: 100%;
        padding: 4px 8px;
        border: none;
        background: none;
        cursor: pointer;
        font-size: 0.8rem;
        text-align: left;
        border-bottom: 1px solid #eee;
    }

    .suggestion-item:hover {
        background-color: #f0f0f0;
    }

    .suggestion-item:last-child {
        border-bottom: none;
    }

    /* Voice recognition section styling */
    .voice-recognition-section {
        display: flex;
        align-items: center;
        background-color: #f8f8f8;
        border-radius: 24px;
        padding: 5px 10px;
        margin: 0 10px;
        box-shadow: 0 2px 5px rgba(0,0,0,0.1);
        border: 1px solid #e0e0e0;
    }

    .microphone-button, .send-button {
        width: 40px;
        height: 40px;
        border-radius: 50% !important;
        background-color: #f0f0f0;
        border: 1px solid #ddd !important;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 0 !important;
        margin: 0;
        transition: all 0.2s ease;
        box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    }

    /* Voice wave container styling */
    .voice-wave-container {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 40px;
        height: 40px;
        margin-left: 8px;
        transition: all 0.3s ease;
    }

    .sound-wave-button {
        background: none;
        border: none;
        padding: 0;
        cursor: pointer;
        display: flex;
        align-items: center;
        justify-content: center;
        width: 100%;
        height: 100%;
        transition: transform 0.2s ease;
    }

    .sound-wave-button:hover {
        transform: scale(1.1);
    }

    .sound-wave-button:active {
        transform: scale(0.95);
    }

    .sound-wave-button.active {
        background-color: #e3f2fd;
        border: 2px solid #1976d2;
    }

    .voice-circle-container {
        position: relative;
        display: flex;
        align-items: center;
        justify-content: center;
        width: 100%;
        height: 100%;
        min-width: 40px;
        min-height: 40px;
    }

    .voice-circle {
        width: 28px;
        height: 28px;
        border-radius: 50%;
        background: linear-gradient(
            110deg,
            #063970 0%,
            #1e90ff 20%,
            #63a4ff 40%,
            #2ecc71 50%,
            #1e90ff 60%,
            #63a4ff 80%,
            #063970 100%
        );
        background-size: 300% 300%;
        position: relative;
        transition: all 0.3s ease;
        box-shadow:
            inset -2px -2px 4px rgba(0, 0, 0, 0.6),
            inset 2px 2px 4px rgba(255, 255, 255, 0.4),
            0 0 5px rgba(0, 0, 0, 0.3),
            0 0 10px rgba(30, 144, 255, 0.2);
        /* Fallback solid color in case gradient doesn't work */
        background-color: #1976d2;
    }

    .voice-circle::before {
        content: '';
        position: absolute;
        top: -6px;
        left: -6px;
        width: 40px;
        height: 40px;
        border: 2px solid transparent;
        border-radius: 50%;
        transition: all 0.3s ease;
    }

    .voice-circle.spinning {
        animation:
            rotate 6s linear infinite,
            moveGradient 3s ease infinite,
            float 3s ease-in-out infinite;
    }

    .voice-circle.spinning::before {
        border: 2px solid transparent;
        border-top: 2px solid #4caf50;
        border-right: 2px solid #4caf50;
        animation: spin-reverse 3s linear infinite;
    }

    .voice-circle.processing {
        animation:
            pulse 1.5s ease-in-out infinite,
            moveGradient 2s ease infinite;
        opacity: 0.8;
    }

    .voice-circle.processing::before {
        border: 2px solid #ff9800;
        animation: pulse 1.5s ease-in-out infinite;
    }

    @keyframes moveGradient {
        0% {
            background-position: 0% 50%;
        }
        50% {
            background-position: 100% 50%;
        }
        100% {
            background-position: 0% 50%;
        }
    }

    @keyframes spin-reverse {
        from {
            transform: rotate(0deg);
        }
        to {
            transform: rotate(-360deg);
        }
    }

    @keyframes rotate {
        0% {
            transform: rotate(0deg);
        }
        100% {
            transform: rotate(360deg);
        }
    }

    @keyframes float {
        0% {
            transform: translateY(0);
        }
        50% {
            transform: translateY(-2px);
        }
        100% {
            transform: translateY(0);
        }
    }



    .voice-wave {
        display: flex;
        align-items: center;
        height: 20px;
        gap: 2px;
    }

    .wave-bar {
        display: inline-block;
        width: 3px;
        background-color: #1976d2;
        border-radius: 1px;
        animation: sound 0.5s 0s infinite alternate;
    }

    .wave-bar:nth-child(1) { height: 10px; animation-duration: 0.2s; }
    .wave-bar:nth-child(2) { height: 16px; animation-duration: 0.15s; }
    .wave-bar:nth-child(3) { height: 20px; animation-duration: 0.2s; }
    .wave-bar:nth-child(4) { height: 14px; animation-duration: 0.25s; }
    .wave-bar:nth-child(5) { height: 8px; animation-duration: 0.3s; }

    @keyframes sound {
        0% { height: 3px; }
        100% { height: 100%; }
    }

    .microphone-button:hover, .send-button:hover {
        background-color: #e8e8e8;
        box-shadow: 0 3px 6px rgba(0,0,0,0.15);
    }

    .microphone-button i, .send-button i {
        font-size: 18px;
        color: #555;
    }

    .send-button {
        background-color: #e3f2fd;
        border-color: #90caf9 !important;
    }

    .send-button:hover {
        background-color: #bbdefb;
    }

    .send-button i {
        color: #1976d2;
    }

    .microphone-button.recording {
        background-color: #ffeeee;
        border-color: #ff4d4d !important;
        animation: pulse 1.5s infinite;
    }

    .microphone-button.recording i {
        color: #f44336;
    }

    .microphone-button.processing {
        background-color: #f5f5f5;
        opacity: 0.8;
        cursor: not-allowed;
    }

    .loading-circle {
        width: 18px;
        height: 18px;
        border: 2px solid #ccc;
        border-top-color: #3498db;
        border-radius: 50%;
        animation: spin 1s linear infinite;
    }

    .vertical-divider {
        width: 2px;
        height: 45px; /* Adjust the height as needed */
        background-color: #ccc; /* Adjust the color as needed */
        margin: 0 20px; /* Adjust the margin as needed */
    }
</style>
