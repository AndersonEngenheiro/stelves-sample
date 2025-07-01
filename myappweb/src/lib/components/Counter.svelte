<script lang="ts">
    export let initialCount: number = 0;

    let count: number = initialCount ;
    function handleClick(){
        count += 1;
    }
</script>

<button on:click={handleClick}>{count}</button>