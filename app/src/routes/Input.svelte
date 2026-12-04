<script lang="js">
	import { onMount } from "svelte";


// @ts-nocheck
    let {content, idTodo, idElement, ...props} = $props()
    /*** @type {HTMLInputElement}*/ 
    let input
    
    function updateContent(){
      props.changeElementContent(idTodo, idElement, input.value)
    }

    // function addInputWhenEnter(event){
    //     console.log(event)
    //     if (event.keyCode == 13) {
    //         props.addTodoElement(idTodo, "point")
            
    //     }
    // }

    

    onMount(() => {
        if (props.focus) {
            input.focus()
        }
	});

</script>
<div class="relative">
    <div class="absolute -left-5 prevent-select">&#8226;</div>
    <input bind:this={input} class="w-full courier-font p-1" onfocusout={() => updateContent()} onkeydown={(event) => props.addElementWhenEnter(event, "point")} value={content}>
</div>

<style>
    .courier-font{
        font-family: 'Courier New', Courier, monospace;
    }
</style>