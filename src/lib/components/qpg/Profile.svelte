<script>
  export let name = "User Name";
  export let avatarUrl = null;
</script>

<div class="flex items-center gap-2">
  <div class="w-10 h-10 rounded-full bg-gray-300 flex items-center justify-center overflow-hidden">
    {#if avatarUrl}
      <img src={avatarUrl || "/placeholder.svg"} alt={name} class="w-full h-full object-cover" />
    {:else}
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6 text-gray-500">
        <path fill-rule="evenodd" d="M7.5 6a4.5 4.5 0 119 0 4.5 4.5 0 01-9 0zM3.751 20.105a8.25 8.25 0 0116.498 0 .75.75 0 01-.437.695A18.683 18.683 0 0112 22.5c-2.786 0-5.433-.608-7.812-1.7a.75.75 0 01-.437-.695z" clip-rule="evenodd" />
      </svg>
    {/if}
  </div>
  <span class="text-base font-medium text-gray-800">{name}</span>
</div>