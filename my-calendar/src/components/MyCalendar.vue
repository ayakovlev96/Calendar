<template>
<div class="my-calendar">
<div class="my-calendar-header"> 
  <button @click="onPrevMonthClick" class="header-button">&#9668;</button>
      <span>{{ currentMonthName }} {{ currentYear }}</span>
      <button @click="onNextMonthClick" class="header-button">&#9658;</button>
</div>
   <div class="language-selector">
      <label > Текущий язык:</label>
      <select v-model="default_language">
        <option value="ru">Русский</option>
        <option value="en">English</option>
      </select>
    </div>

<div class="my-calendar-container"> 
<div class="my-calendar-weekdays"> 
<div v-for="day in days" :key="day">{{ day }}</div>
</div>

<div class="my-calendar-grid"> 
  <div v-for="(day, ind) in calendarDays"
  @click="onDateSelect(day)"
          :key="ind"
            class="day-cell"
              :class="{'selected-date':isSelected(day)}">
          {{ day.getDate() }}
      </div>
</div>
</div>
</div>
</template>

<script>
export default {
  name: 'MyCalendar',
  props:{
  initialDate: {
      type: String,
      default: null
    }
  },
  data() {
    return {
      currentDate: new Date(),
      selectedDate: null,                  
      default_language:'ru',
      languages:{
        ru:{
            days:['Пн','Вт','Ср','Чт','Пт','Сб','Вс'],
            month:['Январь','Февраль','Март','Апрель','Май','Июнь','Июль','Август','Сентябрь','Октябрь','Ноябрь','Декабрь']

        },
        en:{
            days:['Mon','Tue','Wed','Thu','Fri','Sat','Sun'],
            month:['January','February','March','April','May','June','July','August','September','October','November','December']
        }
      }
    }
  },
  computed: {
    days(){
        return this.languages[this.default_language].days
    },
    currentMonth(){
        return this.currentDate.getMonth()
    },
    currentYear(){
        return this.currentDate.getFullYear()
    },
    currentMonthName(){
        return this.languages[this.default_language].month[this.currentMonth]
    },
    calendarDays(){
      const firstDayOfMonth = new Date(this.currentYear, this.currentMonth, 1)
      const lastDayOfMonth = new Date(this.currentYear, this.currentMonth+1, 0)
      const dayOfWeek = firstDayOfMonth.getDay()
        let dayOfWeekCurrentIndex = 0
        if(dayOfWeek===0)
        dayOfWeekCurrentIndex  = 6
        else dayOfWeekCurrentIndex = dayOfWeek -1 

            const dayArray = []
            const prevMonth = new Date(this.currentYear, this.currentMonth, 0)
            const prevMonthDaysCount = prevMonth.getDate()

            for (let i = dayOfWeekCurrentIndex -1 ; i>=0; i--){
                dayArray.push(new Date(this.currentYear, this.currentMonth-1,prevMonthDaysCount-i))
            }
            for(let i = 1;i<=lastDayOfMonth.getDate();i++){
                dayArray.push(new Date(this.currentYear, this.currentMonth,i))
            }
     
        const remainingDays = 42 - dayArray.length
            for(let i = 1; i<= remainingDays;i++){
                dayArray.push(new Date(this.currentYear, this.currentMonth+1, i));
            }
            return dayArray
    }
  },
  created(){
    if(this.initialDate){
           let splitedDate = this.initialDate.split('-').map((item) => Number(item))
           this.selectedDate = new Date(splitedDate[0],splitedDate[1]-1,splitedDate[2])
           this.currentDate = new Date(splitedDate[0],splitedDate[1]-1,1)
                        }
    else this.currentDate = new Date()

  },
  methods: {
    onPrevMonthClick(){
        this.currentDate = new Date(this.currentYear,this.currentMonth-1,1)
    },
    onNextMonthClick(){
        this.currentDate = new Date(this.currentYear,this.currentMonth+1,1)
    },
    outsideMonth(day){
      return day.getMonth()!==this.currentMonth
    },
    isSelected(day){
    if (this.isSelected&&!this.outsideMonth(day)){
        return day.getDate() === this.selectedDate.getDate() &&
    day.getMonth() === this.selectedDate.getMonth() &&
    day.getFullYear() === this.selectedDate.getFullYear();
    }
    else return   
},
     convertDate(str) {
    let date = new Date(str),
    mnth = ("0" + (date.getMonth() + 1)).slice(-2),
    day = ("0" + date.getDate()).slice(-2);
  return [date.getFullYear(), mnth, day].join("-");
},
    onDateSelect(day){
      if(this.outsideMonth(day)){
        this.currentDate = day
      }
      this.selectedDate= day
      this.$emit('on-select-date', this.convertDate(this.selectedDate));
                    }
           }
};
</script>

<style>
.my-calendar{
  margin: 20px auto;
  max-width: 420px;
  border: 1px solid #f0f2f5;
}
.my-calendar-header{
    display:flex;
    align-items:center;
    justify-content:space-between;
    font-size:20px;
    padding:12px;
    border-bottom:1px solid #f0f2f5;
    background-color:#f7f7f7;
}
.language-selector{
    display:flex;
    flex-direction:row;
    gap:8px;
    padding:12px;
    background-color: #f7f7f7;
}
.my-calendar-container{

}
.my-calendar-weekdays{
grid-template-columns:repeat(7, 1fr);
display:grid;
text-align:center;
background-color: #e9e9e9;
font-size: 1em;
padding: 12px 0;
}
.my-calendar-grid{
    grid-template-columns:repeat(7, 1fr);
    display:grid;
    text-align:center;
}
.selected-date{
  border: 1px solid #75befa;
  display: flex;
  justify-content: center;
  align-items: center;
  margin: auto;
}
.day-cell{
  padding:12px;
}
.day-cell:hover{
  background-color:#f0f0f0;
}
.header-button{
  font-size:20px;
  height:32px;
  border: none;
  background: none;
}
.header-button:hover{
  color: #7a7d7b;
}
</style>
