<template>
  <v-container fluid>
    <category-grid :title="title" :cards="cards" />
    <category-grid :title="locationTitle" :cards="locationCards" />
  </v-container>
</template>

<script>
import categoryGrid from '@/components/CategoryGrid.vue'
export default {
  components: categoryGrid,

  data: () => ({
    title: '',
    cards: [
      {
        title: 'Паставыя',
        src: require('@/assets/img/category/cmok.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні паставыя', 'песні піліпаўскія'], t: 'Паставыя' } },
        tags: ['песні паставыя']
      },
      {
        title: 'Калядныя',
        src: require('@/assets/img/category/kalyadi.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні калядныя'], t: 'Калядныя' } },
        tags: ['песні калядныя']
      },
      {
        title: 'Жаніцьба Цярэшкі',
        src: require('@/assets/img/category/ciareszka.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['жаніцьба Цярэшкі', 'прыпеўкі да "Жаніцьбы Цярэшкі"'], t: 'Жаіцьба Цярэшкі' } },
        tags: ['жаніцьба Цярэшкі', 'прыпеўкі да "Жаніцьбы Цярэшкі"']
      },
      {
        title: 'Масленічныя',
        src: require('@/assets/img/category/maslenka.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['масленіца'], t: 'Масленічныя' } },
        tags: ['масленіца']
      },
      {
        title: 'Гуканне Вясны',
        src: require('@/assets/img/category/gukanne.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні гукальныя', 'гуканне вясны', 'загуканні'], t: 'Гуканне Вясны' } }

      },
      {
        title: 'Вялікдзень',
        src: require('@/assets/img/category/vyalikden.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['вялікдзень', 'валачобнікі'], t: 'Вялікдзень' } }

      },
      {
        title: 'Юр\'я',
        src: require('@/assets/img/category/yurya.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['Юр\'я'], t: 'Юр\'я' } }
      },
      {
        title: 'Купальскія',
        src: require('@/assets/img/category/kupalle.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні купальскія', 'песні пятроўскія'], t: 'Купальскія і пятроўскія' } }
      },
      {
        title: 'Касарскія',
        src: require('@/assets/img/category/kasarskia.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні сенакосныя / касарскія / пакосныя'], t: 'Касарскія' } }
      },
      {
        title: 'Жніўныя',
        src: require('@/assets/img/category/zhniuniya.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні жніўныя', 'жніво'], t: 'Жніўныя' } }
      },
      {
        title: 'Восеньскія',
        src: require('@/assets/img/category/vosenskiya.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні восеньскія'], t: 'Восеньскія' } }
      },
      {
        title: 'Пазаабрадавыя',
        src: require('@/assets/img/category/pazaabrad.jpg'),
        lg: 6,
        toLink: { path: '/search', query: { tags: ['песні пазаабрадавыя'], t: 'Пазаабрадавыя песні' } },
        height: '400px'
      },
      {
        title: 'Вяселле',
        src: require('@/assets/img/category/vyaselle.jpg'),
        lg: 6,
        toLink: { path: '/search', query: { tags: ['песні вясельныя'], t: 'Вяселле' } },
        height: '400px'
      },
      {
        title: 'Хрэсбінныя',
        src: require('@/assets/img/category/radzini.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні радзінныя/хрэсбінныя'], t: 'Радзінныя/хрэсбінныя' } }
      },
      {
        title: 'Жартоўныя',
        src: require('@/assets/img/category/zhart.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні жартоўныя'], t: 'Жартоўныя' } },
        tags: ['песні жартоўныя']
      },
      {
        title: 'Лірычныя',
        src: require('@/assets/img/category/lirica.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні лірычныя'], t: 'Лірычныя' } },
        tags: ['песні лірычныя']
      },
      {
        title: 'Рэкруцкія',
        src: require('@/assets/img/category/recrut.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['песні рэкруцкія', 'песні салдацкія'], t: 'Рэкруцкія' } },
        tags: ['песні рэкруцкія']
      },
      {
        title: 'Калына-малына (плэйліст)',
        src: require('@/assets/img/category/kalyna_malyna.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { tags: ['playlist_kalyna-malyna'], t: 'Калына-малына' } },
        tags: ['playlist_kalyna-malyna']
      }
    ],
    locationTitle: 'Абраныя лакацыі',
    locationCards: [
      {
        title: '',
        src: require('@/assets/img/category/locations/zhitkavitski.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { loc: 'Жыткавіцкі раён', t: 'Жыткавіцкі раён' } },
        text: 'Жыткавіцкі раён'
      },
      {
        title: '',
        src: require('@/assets/img/category/locations/lelchistki.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { loc: 'Лельчыцкі раён', t: 'Лельчыцкі раён' } },
        text: 'Лельчыцкі раён'
      },
      {
        title: '',
        src: require('@/assets/img/category/locations/pinski.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { loc: 'Пінскі раён', t: 'Пінскі раён' } },
        text: 'Пінскі раён'
      },
      {
        title: '',
        src: require('@/assets/img/category/locations/smargon.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { loc: 'Смаргонскі раён', t: 'Смаргонскі раён' } },
        text: 'Смаргонскі раён'
      },
      {
        title: '',
        src: require('@/assets/img/category/locations/garadotski.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { loc: 'Гарадоцкі раён', t: 'Гарадоцкі раён' } },
        text: 'Гарадоцкі раён'
      },
      {
        title: '',
        src: require('@/assets/img/category/locations/krasnapolski.jpg'),
        flex: 6,
        lg: 3,
        toLink: { path: '/search', query: { loc: 'Краснапольскі раён', t: 'Краснапольскі раён' } },
        text: 'Краснапольскі раён'
      }
    ]
  })
}
</script>
