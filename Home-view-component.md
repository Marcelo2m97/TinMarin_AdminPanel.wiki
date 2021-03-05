This page is about the composition of the Home view in the project. This view has 9 components, not all of this are shown at once. This components are the following:
* Loader
* HomeNavBar
* EducationAreaTable
* ExhibitionTable
* FaqTable
* RecommendationTable
* RecommendedWebsiteTable
* SuggestionTable
* SuggestionTypeTable

The only component that is shown all the time in the view is the _HomeNavBar_, this one is the one who helps the system to indicate which of the components should be shown on screen. If you want to know more about each element you can click on it to be redirected to its exaplaination page.

## template
```html
<template>
  <loader v-if="isLoading" />
  <home-nav-bar />
  <education-area-table :class="views[0].active ? '' : 'hide'" />
  <exhibition-table :class="views[2].active ? '' : 'hide'" />
  <faq-table :class="views[3].active ? '' : 'hide'"/>
  <recommendation-table :class="views[4].active ? '' : 'hide'" />
  <recommended-website-table :class="views[5].active ? '' : 'hide'" />
  <suggestion-table :class="views[6].active ? '' : 'hide'" />
  <suggestion-type-table :class="views[7].active ? '' : 'hide'" />
</template>
```
In this template, the _loader_ tag is conditionated by the _isLoading_ flag created with Vuex. As we preveiously said the _HomeNavBar_ is on screen all the time. The rest of the tags are hidden with the class _hide_ provided by **Materialize.css** if the flag created for each one with Vuex is false, otherwise it is shown.

## script
This view needs to import all of the components mentioned above and also the _mapState_ element to access the values of the properties contained in the _state_ object.
```javascript
import Loader from '../components/general/Loader.vue'
import EducationAreaTable from '../components/home/EducationAreaTable.vue'
import ExhibitionTable from '../components/home/ExhibitionTable.vue'
import FaqTable from '../components/home/FAQTable.vue'
import RecommendationTable from '../components/home/RecommendationTable.vue'
import RecommendedWebsiteTable from '../components/home/RecommendedWebsiteTable.vue'
import SuggestionTable from '../components/home/SuggestionTable.vue'
import SuggestionTypeTable from '../components/home/SuggestionTypeTable.vue'
import HomeNavBar from '../components/home/HomeNavBar.vue'
import { mapState } from 'vuex'
```

The first thing is to call, in the _mapState_, the properties in the _state_ object that are going to be needed in this view. In this case we call the _views_ array and the _isLoading_ flag. All this methology is made in the _computed_ property.
```javascript
computed: {
  ...mapState(['views', 'isLoading'])
}
```

Then we stablish the components we are going to use, so we can call them in the _template_ apart as tags.
```javascript
components: {
  Loader,
  HomeNavBar,
  EducationAreaTable,
  ExhibitionTable,
  FaqTable,
  RecommendationTable,
  RecommendedWebsiteTable,
  SuggestionTable,
  SuggestionTypeTable
}
```

To end with this view, we check in the _created_ property if the user is logged or not by using a getter method called _loggedIn_, which you can read more about it in the [Vuex page](https://github.com/Marcelo2m97/TinMarin_AdminPanel/wiki/Vuex). If the user is logged, it is checked if the app is in a loading state by checking the _isLoading_ flag so if it is true it switches to false. If the user is not logged the app pushes the user to the initial login form.
```javascript
created () {
  const loggedIn = this.$store.getters.loggedIn
  if (!loggedIn) {
    this.$router.push('/')
  } else {
    if (this.isLoading) {
      this.$store.dispatch('changeLoadingState')
    }
  }
}
```