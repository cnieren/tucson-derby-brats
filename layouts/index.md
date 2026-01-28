{{ define "main" }}
<div class="ph3 ph5-ns pv5">
  <h1 class="f1 lh-title">{{ .Title }}</h1>
  <div class="f3 lh-copy measure">
    {{ .Content }}
  </div>
</div>
{{ end }}