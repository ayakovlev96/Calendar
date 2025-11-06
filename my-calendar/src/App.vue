<template>
  <div id="app">
    <h1>Компонент Календарь</h1>
    <MyCalendar :initialDate="initialDate" @on-select-date="handleDateUpdate" /> 
    Выбранная дата: {{finalDate?finalDate:'---'}}
  </div>
</template>

<script>
import MyCalendar from './components/MyCalendar.vue';

export default {
  name: 'App',
  components: {
    MyCalendar 
  },
  data() {
return{
  initialDate:'2025-11-06',
  finalDate:null
      }
  },
  methods: {
    handleDateUpdate(date){
this.finalDate = date
    }
  }
};
</script>

<style>
/* Стили App.vue */
</style>