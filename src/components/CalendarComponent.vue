<script setup>
import { ref, onMounted } from 'vue';

const days_eng = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];
const days_rus = ['Пон', 'Вт', 'Ср', 'Чт', 'Пт', 'Суб', 'Вс'];

const month = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12];

const month_array = {
    1: "Jan",
    2: "Feb",
    3: "Mar",
    4: "Apr",
    5: "May",
    6: "Jun",
    7: "Jul",
    8: "Avg",
    9: "Sep",
    10: "Oct",
    11: "Nov",
    12: "Dec"
}

const now = new Date();


const current_date = ref('');

const current_year = ref(now.getYear());
const current_month = ref(now.getMonth());
const current_day = ref(now.getDay());

const number_of_days = ref(30);

const days_array = ref([]);

function changeMonth(status){
    switch (status){
        case 'decrease':
            if(current_month.value == 1){
                current_year.value--;
                current_month.value = 12;
            }
            else
                current_month.value--;
            break;
        case 'increase':
            if(current_month.value == 12){
                current_year.value++;
                current_month.value = 1;
            }
            else
                current_month.value++;
            break;
    }
    number_of_days.value = new Date(current_year.value, current_month.value, 0).getDate();
    
    calculateDays();
}
function dateChose(day){
    var object_date = {
        "day": day,
        "month": current_month.value,
        "year": current_year.value,
        "number_of_days": number_of_days.value
    };
    current_day.value = day;
    localStorage.setItem('active_date', JSON.stringify(object_date));
    current_date.value = current_year.value+'-'+current_month.value+'-'+day;
}

onMounted(()=>{
 //current_day.value = 2;
 if(localStorage.getItem("active_date") !== null){
    const active_date = JSON.parse(localStorage.getItem("active_date"));
    current_month.value = active_date.month;
    current_year.value = active_date.year;
    number_of_days.value= Number(active_date.number_of_days);
    current_day.value = Number(active_date.day);
    current_date.value = current_year.value+"-"+current_month.value+"-"+current_day.value;
 }
 calculateDays();
})

function calculateDays(){
 let first_day = new Date(current_year.value, current_month.value-1, 1);

 let days_in_month = 1;
 days_array.value = [];
 while(days_in_month <= number_of_days.value){
    if(days_in_month == 1){
        for(var days_of_the_week=1; days_of_the_week<=7; days_of_the_week++){
            if(days_of_the_week < first_day.getDay()){
                days_array.value.push(null);
            }
            else{
                days_array.value.push(1);
                days_in_month++;
                break;
            }    
        }
    }
    days_array.value.push(days_in_month);
    days_in_month++;
 }
}
</script>

<template>
    <h1>Calendar, hello!</h1>
    
    <div class = "calendar-header">
        <button v-on:click = "changeMonth('decrease')" class = "calendar-controls">
            &#x25C0;	
        </button>
            {{month_array[current_month]}} {{current_year}}
        <button v-on:click = "changeMonth('increase')" class = "calendar-controls">
             &#9654;
        </button>
    </div>
    <div class="calendar-grid">
        <div class="days-grid">
            <div
                v-for="day, index in days_eng"
                v-bind:key="index"
                class="day"
            >{{ day }}</div>
        </div>
        <div class="date-grid">
            <div class="date"
                v-for="day, index in days_array"
                :key = "index"
            >
                <!--<div 
                    class="val active"
                    v-if="(current_year+'-'+current_month+'-'+day) == current_date"
                    v-on:click="dateChose(day)"   
                    >
                    {{ day }}
                    
                </div>
                <div 
                    class="val"
                    v-else
                    v-on:click="dateChose(day)"   
                    >
                    {{ day }}
                </div> -->
                <div 
                class="val"
                :class="{ active: current_year+'-'+current_month+'-'+day === current_date }"
                v-on:click="dateChose(day)"   
                >
                    {{ day }}
                </div>
                
            </div>
        </div>
    </div>
</template>

<style scoped lang="scss">
.calendar-controls{
    color: white;
    cursor: pointer;
    background-color: #1f6fbd;
    border: none;
    border-radius: 3px;
    padding: 5px 15px;
    &:active{
       background-color: #12416f;
    }
}
.calendar-grid{
        margin-top: 15px;
        display: grid;
        gap: 20px;
        user-select: none;

        .days-grid{
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            justify-content: space-between;
            align-items: center;
            .day{
                text-align: center;
                font-weight: bold;
            }
        }
        .date-grid{
            display: grid;
            grid-template-columns: repeat(7, 1fr);
            justify-content: space-between;
            align-items: center;
            row-gap: 20px;
            .date{
                display: flex;
                justify-content: center;
                cursor: pointer;
                .val{
                    width: 12px;
                    height: 12px;
                    text-align: center;
                    border-radius: 50%;
                    display: flex;
                    align-items: center;
                    justify-content: center;
                    padding: 10px;
                    position: relative;
                    &.active{
                        background-color:#4861a3;
                        color: white;
                    }
                }
            }
        }
    }

</style>
