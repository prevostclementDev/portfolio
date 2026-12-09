<script lang="ts" setup>

</script>

<template>
  <div id="expertises">
    
      <div class="topTitle">
        <CoreTextH2 color="primary">Une approche global, avec trois expertises.</CoreTextH2>
        <CoreTextSubtitle color="secondary">Un interlocuter pour votre projet, du design à la production, je vous accompagne sur l’ensemble de votre projet.</CoreTextSubtitle>
      </div>

      <div class="content">
        <div class="expertise">
          <div class="lineBox">
            <CoreTextH3 color="secondary">Webdesign</CoreTextH3>
          </div>
          <CoreTextParagraph color="primary">Gagnez en visibilité avec un site web moderne et authentique, qui vous ressemble, facile à utiliser et doté d’un parcours utilisateur cohérent avec votre projet et vos ambitions ! Le tout avec un référencement optimisé.</CoreTextParagraph>
        </div>
        <div class="expertise">
          <div class="lineBox">
            <CoreTextH3 color="secondary">Photographie</CoreTextH3>
          </div>
          <CoreTextParagraph color="primary">Besoin de visuels pour votre site web ou vos réseaux sociaux ? Il est possible de réaliser des photos de vos locaux, de vos équipes… Offrez de beaux visuels à votre communication !</CoreTextParagraph>
        </div>
        <div class="expertise">
          <div class="lineBox">
            <CoreTextH3 color="secondary">Développement</CoreTextH3>
          </div>
          <CoreTextParagraph color="primary">Automatisation de tâches répétitives, développement de solutions sur mesure, sites e-commerce… Je développe des solutions efficaces. À travers le développement, mon objectif est de comprendre votre contexte métier afin de vous proposer des solutions qui vous facilitent certaines tâches au quotidien.</CoreTextParagraph>
        </div>
      </div>

  </div>
</template>

<style lang="scss" scoped>
@import '~/assets/styles/portable.scss';

#expertises {

  .topTitle {
    @include flex( 12px, space-between,flex-start,row,nowrap );
    margin-bottom: 22px;

    span {
      text-align: right;
      margin-top: 14px;

    }

    @media screen and ( max-width : 730px ) {
      flex-direction: column-reverse;

      span {
        text-align: left;

      }
    }
  }

  .content {

    .expertise {
      margin: 16px 0;

        p {
          max-width: 60%;

        }

      .lineBox {
        position: relative;

        &::after {
          content: "";
          position: absolute;
          top: 50%;
          left: 0;
          width: 100%;
          height: 1px;
          background-color: map-get($map: $colors, $key: 'secondary');
          z-index: 1;


        }

        h3 {
          margin-bottom: 8px;
          background-color: map-get($map: $colors, $key: 'white');
          padding: 0 16px 0 0;
          position: relative;
          width: fit-content;
          z-index: 2;

        }

      }

    }

  }

}
</style>