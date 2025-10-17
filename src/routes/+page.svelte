<script lang="ts">
	import Chat, { type Message } from '$lib/components/Chat.svelte';

	let messages = $state<Message[]>([]);
	let isLoading = $state(false);

	function handleSendMessage(text: string) {
		// Add user message
		const userMessage: Message = {
			id: messages.length + 1,
			text: text,
			sender: 'user',
			timestamp: new Date()
		};
		messages = [...messages, userMessage];

		// Here you would typically send the message to your backend/service
		// For now, we'll just simulate a response
		isLoading = true;

		setTimeout(() => {
			const assistantMessage: Message = {
				id: messages.length + 2,
				text: `You said: "${text}". This is a simulated response. Replace this with your actual chat logic.`,
				sender: 'assistant',
				timestamp: new Date()
			};
			messages = [...messages, assistantMessage];
			isLoading = false;
		}, 1000);
	}
</script>

<div class="h-[calc(100vh-8rem)]">
	<Chat
		title="Simple Chat Interface"
		subtitle="A basic chat component"
		{messages}
		{isLoading}
		onSendMessage={handleSendMessage}
		showWelcomeMessage={true}
	/>
</div>
