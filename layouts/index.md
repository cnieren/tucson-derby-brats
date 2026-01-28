{{ define "main" }}
<div class="homepage-wrapper">
  
  <section class="hero-section ph3 ph5-ns pv6 mb4">
    <div class="hero-content mw7 center tc">
      <h1 class="f-headline-l f1 lh-title mb3 prickly-pear">
        {{ .Title }}
      </h1>
      <p class="f3 fw4 white-80 measure-wide center">
        {{ .Description }}
      </p>
      <div class="mt4">
        <a href="/join-us" class="punk-button pa3 dib">Recruitment Starts Now</a>
      </div>
    </div>
  </section>

  <section class="ph3 ph5-ns pv4 bg-white black zine-body shadow-5 mw8 center rotate-1">
    <div class="lh-copy f4 measure-wide center">
      {{ .Content }}
    </div>
  </section>

</div>
{{ end }}