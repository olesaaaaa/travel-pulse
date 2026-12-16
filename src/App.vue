


<template>
  <div class="app">
    <header class="header">
      <div class="container header-inner">
        <div class="logo">🌍 Travel Pulse</div>
        <input class="search" placeholder="Поиск" />
        <span>RUS</span>
        <button class="login-btn">Вход</button>
      </div>
    </header>

    <section class="hero">
      <div class="container">
        <h1>Миллионы выгодных путешествий. Один умный поиск.</h1>
        <div class="form">
          <input placeholder="Откуда: Иркутск (IKT)" />
          <input placeholder="Куда: Страна, город..." />
          <input placeholder="Туда: Выбрать дату" />
          <input placeholder="Обратно: Выбрать дату" />
          <input placeholder="Путешественники: 1 взрослый" />
          <input placeholder="Класс: Эконом" />
          <button class="btn-orange">Поиск</button>
        </div>
      </div>
    </section>

    <section class="container">
      <h2>Популярные направления</h2>
      <div class="dest-grid">
        <div class="dest" v-for="d in destinations" :key="d.name">
          <img :src="d.img" :alt="d.name" />
          <p>{{ d.name }}</p>
        </div>
      </div>
    </section>

    <section class="container">
      <h2>Найти популярные туры</h2>
      <div class="tour-grid">
        <article class="tour-card" v-for="t in tours" :key="t.id">
          <img :src="t.img" :alt="t.title" />
          <p class="loc">{{ t.location }}</p>
          <h3>{{ t.title }}</h3>
          <div class="rate">{{ t.rating }} ★</div>
        </article>
      </div>
    </section>

    <section class="container">
      <h2>Начните планировать поездку</h2>
      <div class="plan-tabs">
        <button class="plan-tab active">Регион</button>
        <button class="plan-tab">Страна</button>
        <button class="plan-tab">Аэропорт</button>
        <button class="plan-tab">Город</button>
      </div>
      <div class="plan-links">
        <a v-for="l in planLinks" :key="l">{{ l }}</a>
      </div>
    </section>

    <footer class="footer">
      <div class="container">
        <p>TravelPulse © 2020-2025. Поиск лучших туров в любой точке мира.</p>
      </div>
    </footer>
  </div>
</template>

<script setup>
const base = 'https://olesaaaaa.github.io/travel-pulse/travel-pulse/'

const destinations = [
  { name: 'Париж', img: base + 'paris.jpg' },
  { name: 'Рим', img: base + 'rome.jpg' },
  { name: 'Бали', img: base + 'bali.jpg' },
  { name: 'Байкал', img: base + 'baikal.jpg' },
]

const tours = [
  { id: 1, location: 'France, Paris', title: 'DisneyLand - экскурсии, питание, отель.', rating: 4.7, img: base + 'paris.jpg' },
  { id: 2, location: 'Italy, Roma', title: 'Coliseum - экскурсии, питание, отель.', rating: 4.2, img: base + 'rome.jpg' },
  { id: 3, location: 'Indonesia, Bali', title: 'Tanakh-Lot - экскурсии, питание, отель.', rating: 5.0, img: base + 'bali.jpg' },
  { id: 4, location: 'Russia, Irkutsk', title: 'Olkhon - экскурсии, питание, отель.', rating: 4.0, img: base + 'baikal.jpg' },
  { id: 5, location: 'China', title: 'The Great Wall of China - экскурсии, питание, отель.', rating: 4.1, img: base + 'china.jpg' },
  { id: 6, location: 'UAE, Dubai', title: 'Burj Khalifa - экскурсии, питание, отель.', rating: 4.8, img: base + 'dubai.jpg' },
]

const planLinks = [
  'Дешевые билеты туда-обратно в Париж',
  'Билеты сюда: Канарские острова',
  'Билеты сюда: Каталония',
  'Рейсы сюда: Токио',
  'Дешевые билеты туда-обратно в Пекин',
  'Билеты сюда: Ереван',
  'Билеты сюда: Бангкок',
  'Иркутск: дешевые билеты туда-обратно',
  'Рейсы сюда: Дубай',
]
</script>

<style scoped>
.header { background: var(--blue); color: #fff; padding: 12px 0;


}
.header-inner { display: flex; align-items: center; gap: 16px; }
.logo { font-weight: 800; font-size: 15px; }
.search { flex: 1; border-radius: 20px; border: none; padding: 8px 14px; }
.login-btn { background: none; border: none; color: #fff; cursor: pointer; }

.hero { background: var(--blue); color: #fff; padding: 24px 0 40px; }
.hero h1 { font-size: 28px; font-weight: 800; margin-bottom: 20px; max-width: 600px; }
.form { display: grid; grid-template-columns: repeat(6, 1fr) auto; gap: 10px; }
.form input { border-radius: 8px; border: none; padding: 10px; font-size: 13px; }

.container { max-width: 1200px; margin: 0 auto; padding: 0 20px; }
h2 { font-size: 22px; font-weight: 800; margin: 40px 0 16px; }

.dest-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px; text-align: center; }
.dest img { width: 140px; height: 140px; border-radius: 50%; object-fit: cover; }
.dest p { margin-top: 8px; font-weight: 600; }

.tour-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
.tour-card { border: 1px solid var(--border); border-radius: 12px; overflow: hidden; }
.tour-card img { width: 100%; height: 150px; object-fit: cover; }
.tour-card p, .tour-card h3, .rate { padding: 0 10px; }
.loc { font-size: 11px; color: var(--gray); }
.tour-card h3 { font-size: 13px; margin: 4px 0; }
.rate { font-size: 12px; font-weight: 700; margin-bottom: 10px; }

.plan-tabs { display: flex; gap: 10px; margin-bottom: 16px; }
.plan-tab { border: 1px solid var(--border); background: #fff; border-radius: 20px; padding: 6px 16px; cursor: pointer; }
.plan-tab.active { background: var(--blue); color: #fff; border-color: var(--blue); }
.plan-links { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px 40px; }
.plan-links a { color: var(--blue); font-size: 13px; text-decoration: none; }

.footer { background: var(--blue); color: #fff; padding: 30px 0; margin-top: 40px; font-size: 13px; }

@media (max-width: 768px) {
  .form { grid-template-columns: repeat(2, 1fr); }
  .form .btn-orange { grid-column: span 2; }
  .dest-grid, .tour-grid { grid-template-columns: repeat(2, 1fr); }
  .plan-links { grid-template-columns: 1fr; }
  .search { display: none; }
}
</style>