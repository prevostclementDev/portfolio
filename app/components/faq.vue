<script lang="ts" setup>
const faqs = [
  {
    question: 'Combien de temps faut-il pour créer un site internet ?',
    answer: 'Chaque projet a son propre périmètre : création, refonte, design ou développement sur mesure. Le premier rendez-vous permet de préciser vos besoins et d’aborder le calendrier de votre projet. Pour un site vitrine comprenant la photographie, le webdesign et le développement, il faut compter 2 à 3 jours maximum !'
  },
  {
    question: 'Peut-on refaire mon site sans perdre mon référencement ?',
    answer: 'Évidemment, nous pouvons conserver votre référencement et même l’améliorer si nécessaire. Une refonte graphique ou conceptuelle ne doit pas vous faire perdre la visibilité que vous avez déjà acquise.'
  },
  {
    question: 'Proposez-vous la maintenance de site internet ?',
    answer: 'C’est possible ! Que vous ayez besoin d’un changement ponctuel ou d’un véritable suivi, avec des mises à jour et des ajouts continus, je vous accompagne sur le long terme.'
  },
  {
    question: 'Travaillez-vous uniquement sur Annecy ?',
    answer: 'Non, je me déplace sur Annecy et ses alentours, notamment jusqu’au Chablais si besoin d’un shooting photo. Si vous souhaitez uniquement une prestation de développement ou de webdesign, tout peut se faire à distance, avec des rendez-vous en visio !'
  },
  {
    question: 'Pourrai-je modifier mon site moi-même ?',
    answer: 'Oui, l’objectif est de vous livrer un produit qui vous appartient à 100 %. Vous pourrez par la suite tout modifier et reprendre la main par vous-même, à l’exception des demandes de développement spécifiques qui nécessitent des connaissances techniques.'
  }
]
</script>

<template>
  <div id="FAQ">

    <div class="text">
      <CoreTextSubtitle color="secondary"><span class="fs-small">AVANT DE SE LANCER</span></CoreTextSubtitle>
      <CoreTextH2 color="primary">Des réponses <br> pour avancer.</CoreTextH2>
      <CoreTextParagraph color="fadePrimary">Vous avez un projet en tête, mais pas <br> encore toutes les réponses ? Parlons-en.</CoreTextParagraph>
      <CoreButton 
        text="Me contacter"
        icon="arrowUp"
        :style="'gray'"
        link="/prendre-contact"
      />
    </div>
    <div class="faqContent">
      <CoreFaqList :items="faqs" :default-open="0"></CoreFaqList>
    </div>

  </div>
</template>

<style lang="scss" scoped>
@import '~/assets/styles/portable.scss';

#FAQ {
  @include flex(12px, space-between,flex-start,row,nowrap);

  @media screen and (max-width : 980px) {
      flex-direction: column;

  }

  .text {
    @include flex(12px, flex-start, flex-start,column,nowrap);

    @media screen and (max-width : 980px) {
        width: 100%;

    }

    p {
      margin-bottom: 28px;
      
    }

  }

  .faqContent {
    width: 60%;
    margin-top: 24px;

    @media screen and (max-width : 980px) {
        width: 100%;

    }

  }


}
</style>