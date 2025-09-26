<script>
    export let type = 'button';
    export let full = false;
    export let flex = false;
</script>

<button 
    class="btn"
    type={type === 'button' ? 'button' : 'submit'}
    class:full={full}
    class:flex={flex}
    on:click
>
    <slot></slot>
</button>

<style>
    .full {
        width: 100% !important;
    }

    .flex {
        display: flex;
        align-items: center;
        gap: 5px;
    }
</style>