<script>
  import {Profile} from '$lib/components/qpg';
  
  export let userName = "Mr. Anand";
  export let userAvatar = null;
</script>

<header class="w-full bg-gray-50 border-b py-3 px-4 shadow-sm">
  <div class="container mx-auto flex justify-between items-center">
    <div class="flex-1">
      <!-- Left side content can go here if needed -->
    </div>
    <div>
      <Profile name={userName} avatarUrl={userAvatar} />
    </div>
  </div>
</header>