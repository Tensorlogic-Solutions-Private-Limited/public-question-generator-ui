<script>
	import {  Sidebar , Header} from '$lib/components/qpg';
	 import { questions } from '$lib/stores/qpgStore.js';

	
</script>

<main class="flex h-screen">
    <Sidebar  />
    
	
	<section class="flex-grow h-screen flex flex-col items-center justify-center">
        <Header/>
        <slot></slot>
    </section>
</main>
