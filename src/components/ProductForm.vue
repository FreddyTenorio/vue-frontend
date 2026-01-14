<script setup>
    import { ref , watch} from 'vue';
    import { useProductStore } from '@/stores/product';

    const props = defineProps({productToEdit: Object});
    const emit = defineEmits(['cancel', 'saved']);
    const store = useProductStore();

    const form = ref({name:'', price:'', stock: '', descripction:''});
    const isEditing = ref(false);

    watch(()=>props.productToEdit,(newVal)=>{
        if (newVal){
            form.value={...newVal};
                isEditing.value = true;
            }else{
                resetform();
        }
    });

    
</script>
<template>
    <div class="bg-white ">
        <h2>isEditing? Editar Producto: </h2>
    </div>
</template>