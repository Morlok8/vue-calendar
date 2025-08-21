<script setup>
import { ref, onMounted, defineProps } from 'vue';
//prop that we pass in the component
const props = defineProps(['passed_date'])

const day_names = {
    "rus":
    ['Пон', 'Вт', 'Ср', 'Чт', 'Пт', 'Суб', 'Вс'],
    "eng":
    ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun']
};

const month_array = {
    "eng":{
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
    },
    "rus":{
        1: "Янв",
        2: "Фев",
        3: "Мар",
        4: "Апр",
        5: "Май",
        6: "Июнь",
        7: "Июль",
        8: "Авг",
        9: "Сен",
        10: "Окт",
        11: "Нояб",
        12: "Дек"
    }
    
}

const now = new Date();

const current_year = ref(now.getFullYear());
const current_month = ref(now.getMonth() + 1);
const current_day = ref(now.getDate());

const current_date = ref(current_year.value+'-'+current_month.value+'-'+current_day.value);
// number of days in the month total
const number_of_days = ref(new Date(current_year.value, current_month.value, 0).getDate());

const lang = ref('eng');
// array of shown days of the month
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
//function that activates the chosen date
function dateChose(day){
    let object_date = {
        "day": day,
        "month": current_month.value,
        "year": current_year.value,
        "number_of_days": number_of_days.value
    };
    current_day.value = day;
    localStorage.setItem('active_date', JSON.stringify(object_date));
    current_date.value = current_year.value+'-'+current_month.value+'-'+day;

    alert(current_year.value + ' ' + month_array[lang.value][current_month.value] + ' ' + day);
}

onMounted(()=>{
 // if prop of date is set and user hasn't selected a date yet, the passed one will be active 
 // if user selected a date, it will go into local storage and take priority over passed one 
 if(props.passed_date && localStorage.getItem("active_date") == null){
    let passed_date_array = props.passed_date.split("-");
    //validating the date
    if(
        passed_date_array[1] < 13 &&
        passed_date_array[2] < 32
     )
     { 
        current_year.value = passed_date_array[0];
        current_month.value = passed_date_array[1];
        current_day.value = passed_date_array[2];
        let object_date = {
            "day": parseInt(passed_date_array[2]),
            "month": parseInt(passed_date_array[1]),
            "year": passed_date_array[0],
            "number_of_days": new Date(passed_date_array[0], passed_date_array[1], passed_date_array[2]).getDate()
        };
        current_day.value = passed_date_array[2];
        //saving the date in local storage
        localStorage.setItem('active_date', JSON.stringify(object_date));
        current_date.value = current_year.value+'-'+current_month.value+'-'+current_day.value;
     }
 }
 // if user has already picked data, update the variables to the previously selected info 
 if(localStorage.getItem("active_date") !== null){
    const active_date = JSON.parse(localStorage.getItem("active_date"));
    current_month.value = active_date.month;
    current_year.value = active_date.year;
    number_of_days.value= Number(active_date.number_of_days);
    current_day.value = Number(active_date.day);
    current_date.value = current_year.value+"-"+current_month.value+"-"+current_day.value;
 }

 if(localStorage.getItem("lang") !== null){
    lang.value = localStorage.getItem("lang");
 }
 calculateDays();
})

// function to caluclate the days for any selected month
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

// function to change language
function changeLanguage(){
    lang.value == "eng" ? lang.value = "rus" : lang.value = "eng"; 
    localStorage.setItem("lang", lang.value);
}
</script>

<template>
    <div class = "header">
        <h1>{{ lang == "eng" ? "Welcome to the Calendar app" : "Добро пожаловать в приложение календарь" }}</h1>
        <button v-on:click = "changeLanguage()" class = "language-switch">
                {{ lang == "eng" ? "Переключить на русский" : "Switch to English" }}
        </button>
    </div>
    
    
    <div class = "calendar-header">
        <button v-on:click = "changeMonth('decrease')" class = "calendar-controls">
            &#x25C0;	
        </button>
            {{month_array[lang][current_month]}} {{current_year}}
        <button v-on:click = "changeMonth('increase')" class = "calendar-controls">
             &#9654;
        </button>

        
    </div>
    
    <div class="calendar-dates">
        <div class="days-names">
            <div
                v-for="day, index in day_names[lang]"
                v-bind:key="index"
                class="day"
            >{{ day }}</div>
        </div>
        <div class="date-grid">
            <div class="date"
                v-for="day, index in days_array"
                v-bind:key = "index"
            >
                <div 
                class="val"
                v-bind:class="{ active: current_year+'-'+current_month+'-'+day === current_date }"
                v-on:click="dateChose(day)"   
                >
                    {{ day }}
                </div>
                
            </div>
        </div>
    </div>
</template>

<style scoped lang="scss">
.header{
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding-bottom: 15px;

    .language-switch{
        color: white;
        cursor: pointer;
        background-color: #1f6fbd;
        border: none;
        border-radius: 3px;
        padding: 5px 15px;
        display: flex;
        align-self: unset;
    }
}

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

.calendar-dates{
        margin-top: 15px;
        display: grid;
        gap: 20px;
        user-select: none;

        .days-names{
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
