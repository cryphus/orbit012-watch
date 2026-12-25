<script setup>
import { ref, computed, watch } from 'vue'

// Исходные данные станции. Этот блок уже готов.
const panels = ref(3)
const labs = ref(1)
const homes = ref(2)
const crew = ref(4)
const balance = ref(3000)
const expeditions = ref(0)

// Вычисляемые свойства из прошлого занятия.
// computed: 1. Производство энергии
const energyProduction = computed(() => {
  return panels.value*50
})

// computed: 2. Потребление энергии
const energyConsumption = computed(() => {
  return labs.value*40 + homes.value*20 + crew.value*5
})

// computed: 3. Энергетический баланс
const energyBalance = computed(() => {
  return energyProduction.value-energyConsumption.value
})

// computed: 4. Состояние станции
const stationStatus = computed(() => {
  if (energyBalance.value < 0){
    return 'Авария'
  }
  if (energyBalance.value >= 0 && energyBalance.value <=29){
    return 'Низкий запас энергии'
  }
  if (energyBalance.value >= 30){
    return 'Станция стабильна'
  }
  
})

// computed: 5. Вместимость и свободные места
const maxCrew = computed(() => {
  return homes.value*3
})

const freePlaces = computed(() => {
  return maxCrew.value - crew.value
})

// computed: 6. Проверки доступности покупок
const canBuildPanel = computed(() => {
  if (balance.value >= 500){
    return true
  }
  else{
    return false
  }
})

const canBuildLab = computed(() => {
    if(balance.value>= 800){
      return true
    }
    else{
      return false
    }
})

const canBuildHome = computed(() => {
  if(balance.value>= 600){
    return true
  }
  else{
    return false
  }
})

const canHireCrew = computed(() => {
  if(balance.value >= 200 && freePlaces.value>0){
    return true
  }
  else{
    return false
  }
})

// computed: 7. Готовность к экспедиции
const canLaunch = computed(() => {
  if (energyBalance.value >= 50 && crew.value >= 6 && labs.value>=2){
    return true
  }
  else{
    return false
  }
  
})

// computed: 8. Уровень развития
const stationLevel = computed(() => {
  return 'Не рассчитано'
})

// =====================================================
// НОВАЯ ТЕМА: watch(). Работай с TODO WATCH 1–7.
// Не меняй обработчики кнопок и computed: они уже связаны с интерфейсом.
// =====================================================

const SAVE_KEY = 'orbit-01-watch-save-v1'
const budgetEvent = ref('Пока бюджет не изменялся')
const panelEvent = ref('Количесство солнечных понелей:2')
const statusEvent = ref('Состояние станции:станция стабильна')
const missionEvent = ref('Готовность к  миссие: заблокированно')
const moduleEvent = ref('Изменений не было')
const saveEvent = ref('Автосохранение не реализовано')
const settings = ref({ notifications: true, compact: false })
const settingsEvent = ref('Ожидает TODO 7')

// TODO WATCH 6. Восстановление прогресса (выполняется до наблюдателей).
// Прочитай SAVE_KEY из localStorage. Если ключа нет, оставь исходные значения.
// Используй JSON.parse и присвой сохранённые значения шести ref.
// Дополнительно: обработай некорректный JSON и проверь поля на числа.
function restoreStation() {
  // Твой код здесь.
}

restoreStation()

// ГОТОВЫЙ ПРИМЕР: наблюдаем за бюджетом.
// Первый аргумент — ref (без .value). Второй — callback.
watch(balance, (newValue, oldValue) => {
  budgetEvent.value = `Бюджет: ${oldValue} → ${newValue} CR`
  console.log('[ORBIT] Бюджет:', oldValue, '→', newValue)
})

// TODO WATCH 1. Отслеживание количества солнечных панелей.
// Напиши watch для panels. Когда число изменится, обнови panelEvent.
// Пример результата при первой покупке: «Панели: 3 → 4».
watch(panels, (newValue, oldValue) => {
  panelEvent.value = `Количество солнечных панелей ${oldValue} → ${newValue} CR`
  console.log('[ORBIT] Бюджет:', oldValue, '→', newValue)
})
// TODO WATCH 2. Отслеживание вычисляемого состояния станции.
// Напиши watch для stationStatus. Записывай в statusEvent переход между статусами.
// Например: «Станция стабильна → Низкий запас энергии».
watch(stationStatus, (newValue, oldValue) => {
  statusEvent.value =  `${oldValue} → ${newValue}`})

// TODO WATCH 3. Готовность к миссии.
watch(canLaunch,(newValue,oldValue) =>{
  if (canLaunch.value==true){
    missionEvent.value = 'Экспедиция готова'
  }
  else{
    missionEvent.value='Экспидиция заблокировна'
  }
})
// Отслеживай canLaunch. Записывай в missionEvent «Экспедиция готова»
// или «Экспедиция заблокирована». Используй immediate: true,
// чтобы сообщение появилось сразу после запуска страницы.

// TODO WATCH 4. Наблюдение за несколькими источниками.
watch([labs,crew,homes,expeditions],(newValue)=>{
  moduleEvent.value = `Лаб: ${newValue[0]}, Жильё: ${newValue[1]}, Экипаж: ${newValue[2]}, Миссий: ${newValue[3]}`
})
// Напиши ОДИН watch за массивом [labs, homes, crew, expeditions].
// При изменении любого значения запиши в moduleEvent все четыре
// актуальных числа, например «Лаб: 2, Жильё: 2, Экипаж: 4, Миссий: 0».

// TODO WATCH 5. Автосохранение всех ресурсов.
// Напиши ОДИН watch за [panels, labs, homes, crew, balance, expeditions].
// В callback сформируй объект с одноимёнными полями и сериализуй через JSON.stringify.
// Запиши строку в localStorage под ключом SAVE_KEY.
// Обнови saveEvent: «Прогресс сохранён». Не сохраняй computed или строки телеметрии.
// После этого выполни TODO 6.

// TODO WATCH 7 (бонус). Глубокое наблюдение.
// Напиши watch за settings с параметром deep: true.
// При переключении любого флажка обнови settingsEvent:
// «Уведомления: вкл/выкл, Компактный режим: вкл/выкл».
// Не нужно реализовывать само поведение настроек: это тестовый стенд.

// =====================================================
// ГОТОВАЯ ЧАСТЬ: действия пользователя и интерфейс.
// Здесь ничего менять не требуется.
// =====================================================

function buy(target, cost, allowed) {
  // Дополнительная защита бюджета.
  if (!allowed || balance.value < cost) return
  balance.value -= cost
  target.value++
}

function buildPanel() {
  buy(panels, 500, canBuildPanel.value)
}

function buildLab() {
  buy(labs, 800, canBuildLab.value)
}

function buildHome() {
  buy(homes, 600, canBuildHome.value)
}

function hireCrew() {
  buy(crew, 200, canHireCrew.value)
}

function launchExpedition() {
  if (!canLaunch.value) return
  crew.value -= 6
  balance.value += 2000
  expeditions.value++
}

function resetStation() {
  panels.value = 3
  labs.value = 1
  homes.value = 2
  crew.value = 4
  balance.value = 3000
  expeditions.value = 0
}
</script>

<template>
  <main class="dashboard">
    <header class="topbar">
      <div class="brand"><span class="orbit-logo">O</span><div><span class="eyebrow">ЦЕНТР УПРАВЛЕНИЯ</span><h1>ORBIT-01</h1></div></div>
      <button class="reset" @click="resetStation">Сбросить станцию</button>
    </header>

    <section class="hero">
      <div class="hero-copy">
        <span class="eyebrow">ОРБИТАЛЬНЫЙ КОМПЛЕКС / 01</span>
        <h2>Космическая<br>станция</h2>
        <p>Развивай станцию и подготовь экипаж к экспедиции.</p>
        <span class="status" :class="{ danger: stationStatus === 'Авария', warning: stationStatus === 'Низкий запас энергии', stable: stationStatus === 'Станция стабильна' }">{{ stationStatus }}</span>
        <div class="level">Уровень: <strong>{{ stationLevel }}</strong></div>
      </div>
      <svg class="station-art" viewBox="0 0 440 220" role="img" aria-label="Схематичное изображение космической станции">
        <defs>
          <linearGradient id="module" x1="0" y1="0" x2="0" y2="1"><stop stop-color="#d4e3f5"/><stop offset="1" stop-color="#698099"/></linearGradient>
          <linearGradient id="solar" x1="0" x2="1" y1="0" y2="1"><stop stop-color="#183b79"/><stop offset="1" stop-color="#356eaf"/></linearGradient>
          <radialGradient id="planet"><stop stop-color="#234d83"/><stop offset="1" stop-color="#102840"/></radialGradient>
        </defs>
        <circle cx="360" cy="235" r="165" fill="url(#planet)" stroke="#456080" stroke-width="1"/>
        <ellipse cx="224" cy="105" rx="204" ry="76" fill="none" stroke="#507093" stroke-dasharray="3 7" opacity=".55" transform="rotate(-15 224 105)"/>
        <g fill="#adc4dd" opacity=".7"><circle cx="42" cy="18" r="1.5"/><circle cx="118" cy="29" r="1"/><circle cx="382" cy="18" r="1.6"/><circle cx="412" cy="81" r="1"/><circle cx="36" cy="180" r="1"/><circle cx="165" cy="190" r="1.4"/></g>
        <g transform="translate(220 108) rotate(-12)">
          <path d="M-174 0H174M0-62V62" stroke="#97abc2" stroke-width="9"/>
          <g v-for="x in [-145, -65, 65, 145]" :key="x">
            <rect :x="x-29" y="-70" width="58" height="50" rx="3" fill="url(#solar)" stroke="#79a7e1"/>
            <rect :x="x-29" y="20" width="58" height="50" rx="3" fill="url(#solar)" stroke="#79a7e1"/>
            <path :d="`M${x-10} -70V-20 M${x+10} -70V-20 M${x-29} -45H${x+29} M${x-10} 20V70 M${x+10} 20V70 M${x-29} 45H${x+29}`" stroke="#76a0d6" stroke-width=".8"/>
          </g>
          <rect x="-59" y="-17" width="118" height="34" rx="14" fill="url(#module)" stroke="#d3e5f7"/>
          <rect x="-17" y="-43" width="34" height="86" rx="14" fill="url(#module)" stroke="#d3e5f7"/>
          <circle r="22" fill="#526b87" stroke="#d9e9fa" stroke-width="2"/><circle r="12" fill="#0d304c" stroke="#7dc7f5" stroke-width="2"/>
        </g>
      </svg>
    </section>

    <section class="metrics" aria-label="Показатели станции">
      <article class="metric"><span>Производство</span><strong>{{ energyProduction }} <small>кВт</small></strong><span>Солнечные панели</span></article>
      <article class="metric"><span>Потребление</span><strong>{{ energyConsumption }} <small>кВт</small></strong><span>Модули и экипаж</span></article>
      <article class="metric"><span>Баланс энергии</span><strong :class="{ negative: energyBalance < 0 }">{{ energyBalance }} <small>кВт</small></strong><span>Резерв станции</span></article>
      <article class="metric"><span>Бюджет</span><strong>{{ balance }} <small>CR</small></strong><span>Доступные кредиты</span></article>
    </section>

    <div class="content-grid">
      <section class="panel">
        <header class="section-head"><div><span class="eyebrow">01 / РЕСУРСЫ</span><h2>Развитие станции</h2></div></header>
        <div class="resource"><span class="resource-icon solar">PV</span><div><h3>Солнечные панели <b>{{ panels }}</b></h3><p>+50 кВт производства</p></div><button :disabled="!canBuildPanel" @click="buildPanel">+ 500 CR</button></div>
        <div class="resource"><span class="resource-icon lab">LB</span><div><h3>Лаборатории <b>{{ labs }}</b></h3><p>−40 кВт энергии</p></div><button :disabled="!canBuildLab" @click="buildLab">+ 800 CR</button></div>
        <div class="resource"><span class="resource-icon home">HM</span><div><h3>Жилые модули <b>{{ homes }}</b></h3><p>+3 места · −20 кВт</p></div><button :disabled="!canBuildHome" @click="buildHome">+ 600 CR</button></div>
        <div class="resource"><span class="resource-icon crew">CR</span><div><h3>Космонавты <b>{{ crew }}</b></h3><p>−5 кВт на человека</p></div><button :disabled="!canHireCrew" @click="hireCrew">+ 200 CR</button></div>
        <div class="capacity"><span>Экипаж: <b>{{ crew }} / {{ maxCrew }}</b></span><span>Свободно: <b>{{ freePlaces }}</b></span></div>
      </section>

      <section class="panel mission">
        <header class="section-head"><div><span class="eyebrow">02 / МИССИЯ</span><h2>Экспедиция</h2></div><span class="mission-label">{{ expeditions }} выполнено</span></header>
        <p>Для запуска должны выполняться все три условия одновременно.</p>
        <div class="requirement" :class="{ met: energyBalance >= 50 }"><span class="check">{{ energyBalance >= 50 ? '✓' : '–' }}</span><span>Резерв энергии от 50 кВт</span><b>{{ energyBalance }} / 50</b></div>
        <div class="requirement" :class="{ met: crew >= 6 }"><span class="check">{{ crew >= 6 ? '✓' : '–' }}</span><span>Не менее 6 космонавтов</span><b>{{ crew }} / 6</b></div>
        <div class="requirement" :class="{ met: labs >= 2 }"><span class="check">{{ labs >= 2 ? '✓' : '–' }}</span><span>Не менее 2 лабораторий</span><b>{{ labs }} / 2</b></div>
        <div class="reward"><span>Награда за запуск</span><strong>+2000 CR</strong><small>6 космонавтов покинут станцию</small></div>
        <button class="launch" :disabled="!canLaunch" @click="launchExpedition">Запустить экспедицию</button>
      </section>
    </div>
    <section class="panel watch-panel" aria-label="Практика watch">
      <header class="section-head">
        <div><span class="eyebrow">03 / WATCH LAB</span><h2>Телеметрия и автосохранение</h2></div>
        <span class="mission-label">{{ saveEvent }}</span>
      </header>
      <p>Изменяй состояние станции и наблюдай за реакцией каждого наблюдателя.</p>
      <div class="watch-grid">
        <article class="watch-item"><h3>Пример · Бюджет</h3><p>{{ budgetEvent }}</p></article>
        <article class="watch-item"><h3>TODO 1 · Панели</h3><p>{{ panelEvent }}</p></article>
        <article class="watch-item"><h3>TODO 2 · Состояние станции</h3><p>{{ statusEvent }}</p></article>
        <article class="watch-item"><h3>TODO 3 · Готовность к миссии</h3><p>{{ missionEvent }}</p></article>
        <article class="watch-item"><h3>TODO 4 · Сводка ресурсов</h3><p>{{ moduleEvent }}</p></article>
        <article class="watch-item"><h3>TODO 5–6 · Сохранение и загрузка</h3><p>{{ saveEvent }}</p></article>
      </div>
      <div class="watch-settings">
        <h3>TODO 7 · Вложенные настройки</h3>
        <label><input type="checkbox" v-model="settings.notifications"> Уведомления</label>
        <label><input type="checkbox" v-model="settings.compact"> Компактный режим</label>
        <p>{{ settingsEvent }}</p>
      </div>
    </section>
    <footer>ORBIT-01 / Vue 3 · Практика watch()</footer>
  </main>
</template>

<style scoped>
.watch-panel { margin-top: 14px; }
.watch-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(230px, 1fr)); gap: 10px; margin-top: 16px; }
.watch-item { background: #0e1b2d; border: 1px solid var(--border); border-radius: 10px; padding: 14px; min-width: 0; }
.watch-item h3, .watch-settings h3 { font-size: 14px; color: var(--accent); margin-bottom: 7px; }
.watch-item p, .watch-settings p { overflow-wrap: anywhere; }
.watch-settings { margin-top: 16px; padding-top: 15px; border-top: 1px solid var(--border); }
.watch-settings label { display: inline-flex; align-items: center; gap: 7px; margin: 2px 20px 10px 0; font-size: 14px; }
.watch-settings input { accent-color: #7ce2d0; }
.watch-panel .section-head { flex-wrap: wrap; }
</style>