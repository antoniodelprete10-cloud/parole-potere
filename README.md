# Le parole del potere – Radar QN

Sei dataviz e un numerone sulle egemonie linguistiche, nello stile Radar di Quotidiano Nazionale. Pagine statiche (D3 v7), dati in `data/` (CSV con `;` e virgola decimale).

Indice con anteprime: https://antoniodelprete10-cloud.github.io/parole-potere/

| Dataviz | URL | Fonte |
|---|---|---|
| Le parole del potere | https://antoniodelprete10-cloud.github.io/parole-potere/timeline/ | Sintesi storica; KIIS per il 2022 |
| La lingua della scienza | https://antoniodelprete10-cloud.github.io/parole-potere/scienza/ | R. E. Hamel, AILA Review 20, 2007 (dati Tsunoda 1983, Ammon 1998) |
| L'inglese conquista il vocabolario | https://antoniodelprete10-cloud.github.io/parole-potere/vocabolario/ | A. Zoppetti, Diciamolo in italiano, 2017; A. Bistarelli, inTRAlinea, 2008; De Mauro e Mancini via S. Ondelli, Treccani 2018 |
| La caduta della cortina linguistica | https://antoniodelprete10-cloud.github.io/parole-potere/polonia/ | A. Pawłowski, EFNIL (dati Wróblewska-Pawlak e Strachanowska 2000) |
| L'Ucraina e la lingua di Mosca | https://antoniodelprete10-cloud.github.io/parole-potere/ucraina/ | KIIS, 15 giugno 2026 |
| La geografia del rifiuto | https://antoniodelprete10-cloud.github.io/parole-potere/mappa/ | KIIS, 15 giugno 2026 |
| Quasi tutti studiano inglese | https://antoniodelprete10-cloud.github.io/parole-potere/numerone/ | Eurostat, Foreign language learning statistics (2024) |

## Note sui dati

- Devoto-Oli 1990: circa 1.600 anglicismi (non 1.700), 2017 circa 3.400.
- Grafico 2: il 1900 manca nella fonte originale; le barre sulle scienze naturali sono una rilevazione diversa.
- Polonia: quote sul totale delle lingue insegnate, non percentuali di alunni.
- Mappa: schematica a quadrati, una regione per quadrato; Crimea esclusa, Luhans'k quasi senza intervistati.

## Snippet per il CMS

Ogni snippet contiene l'iframe e lo script inline (`assets/embed.min.js`), che adatta l'altezza e passa il tema del sito. Se in un articolo ci sono più dataviz, lo script può restare in ognuna.

### Le parole del potere

```html
<iframe src="https://antoniodelprete10-cloud.github.io/parole-potere/timeline/" width="100%" height="1160" frameborder="0" scrolling="no" title="Le parole del potere"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var n="https://antoniodelprete10-cloud.github.io",r=window.matchMedia("(prefers-color-scheme: dark)");function d(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(t){return(t.getAttribute("src")||"").indexOf(n+"/")===0})}function c(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:r.matches?"dark":"light"}function s(t){for(;t&&t.nodeType===1;t=t.parentElement){var e=getComputedStyle(t).backgroundColor;if(e&&e!=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(e))return e}return null}function u(t){try{t.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:c(),bg:s(t.parentElement)},n)}catch{}}function a(){d().forEach(u)}window.addEventListener("message",function(t){if(t.origin===n){var e=t.data;!e||e.sentinel!=="radar-qn"||e.type!=="height"||d().forEach(function(i){if(i.contentWindow===t.source){var o=Math.ceil(+e.height);o>0&&2e4>o&&(i.style.height=o+"px"),u(i)}})}}),new MutationObserver(function(){a(),setTimeout(a,400)}).observe(document.documentElement,{attributes:!0,attributeFilter:["data-theme"]}),r.addEventListener&&r.addEventListener("change",a)})()
</script>
```

### La lingua della scienza

```html
<iframe src="https://antoniodelprete10-cloud.github.io/parole-potere/scienza/" width="100%" height="800" frameborder="0" scrolling="no" title="La lingua della scienza"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var n="https://antoniodelprete10-cloud.github.io",r=window.matchMedia("(prefers-color-scheme: dark)");function d(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(t){return(t.getAttribute("src")||"").indexOf(n+"/")===0})}function c(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:r.matches?"dark":"light"}function s(t){for(;t&&t.nodeType===1;t=t.parentElement){var e=getComputedStyle(t).backgroundColor;if(e&&e!=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(e))return e}return null}function u(t){try{t.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:c(),bg:s(t.parentElement)},n)}catch{}}function a(){d().forEach(u)}window.addEventListener("message",function(t){if(t.origin===n){var e=t.data;!e||e.sentinel!=="radar-qn"||e.type!=="height"||d().forEach(function(i){if(i.contentWindow===t.source){var o=Math.ceil(+e.height);o>0&&2e4>o&&(i.style.height=o+"px"),u(i)}})}}),new MutationObserver(function(){a(),setTimeout(a,400)}).observe(document.documentElement,{attributes:!0,attributeFilter:["data-theme"]}),r.addEventListener&&r.addEventListener("change",a)})()
</script>
```

### L'inglese conquista il vocabolario

```html
<iframe src="https://antoniodelprete10-cloud.github.io/parole-potere/vocabolario/" width="100%" height="600" frameborder="0" scrolling="no" title="L'inglese conquista il vocabolario"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var n="https://antoniodelprete10-cloud.github.io",r=window.matchMedia("(prefers-color-scheme: dark)");function d(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(t){return(t.getAttribute("src")||"").indexOf(n+"/")===0})}function c(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:r.matches?"dark":"light"}function s(t){for(;t&&t.nodeType===1;t=t.parentElement){var e=getComputedStyle(t).backgroundColor;if(e&&e!=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(e))return e}return null}function u(t){try{t.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:c(),bg:s(t.parentElement)},n)}catch{}}function a(){d().forEach(u)}window.addEventListener("message",function(t){if(t.origin===n){var e=t.data;!e||e.sentinel!=="radar-qn"||e.type!=="height"||d().forEach(function(i){if(i.contentWindow===t.source){var o=Math.ceil(+e.height);o>0&&2e4>o&&(i.style.height=o+"px"),u(i)}})}}),new MutationObserver(function(){a(),setTimeout(a,400)}).observe(document.documentElement,{attributes:!0,attributeFilter:["data-theme"]}),r.addEventListener&&r.addEventListener("change",a)})()
</script>
```

### La caduta della cortina linguistica

```html
<iframe src="https://antoniodelprete10-cloud.github.io/parole-potere/polonia/" width="100%" height="460" frameborder="0" scrolling="no" title="La caduta della cortina linguistica"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var n="https://antoniodelprete10-cloud.github.io",r=window.matchMedia("(prefers-color-scheme: dark)");function d(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(t){return(t.getAttribute("src")||"").indexOf(n+"/")===0})}function c(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:r.matches?"dark":"light"}function s(t){for(;t&&t.nodeType===1;t=t.parentElement){var e=getComputedStyle(t).backgroundColor;if(e&&e!=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(e))return e}return null}function u(t){try{t.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:c(),bg:s(t.parentElement)},n)}catch{}}function a(){d().forEach(u)}window.addEventListener("message",function(t){if(t.origin===n){var e=t.data;!e||e.sentinel!=="radar-qn"||e.type!=="height"||d().forEach(function(i){if(i.contentWindow===t.source){var o=Math.ceil(+e.height);o>0&&2e4>o&&(i.style.height=o+"px"),u(i)}})}}),new MutationObserver(function(){a(),setTimeout(a,400)}).observe(document.documentElement,{attributes:!0,attributeFilter:["data-theme"]}),r.addEventListener&&r.addEventListener("change",a)})()
</script>
```

### L'Ucraina e la lingua di Mosca

```html
<iframe src="https://antoniodelprete10-cloud.github.io/parole-potere/ucraina/" width="100%" height="780" frameborder="0" scrolling="no" title="L'Ucraina e la lingua di Mosca"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var n="https://antoniodelprete10-cloud.github.io",r=window.matchMedia("(prefers-color-scheme: dark)");function d(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(t){return(t.getAttribute("src")||"").indexOf(n+"/")===0})}function c(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:r.matches?"dark":"light"}function s(t){for(;t&&t.nodeType===1;t=t.parentElement){var e=getComputedStyle(t).backgroundColor;if(e&&e!=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(e))return e}return null}function u(t){try{t.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:c(),bg:s(t.parentElement)},n)}catch{}}function a(){d().forEach(u)}window.addEventListener("message",function(t){if(t.origin===n){var e=t.data;!e||e.sentinel!=="radar-qn"||e.type!=="height"||d().forEach(function(i){if(i.contentWindow===t.source){var o=Math.ceil(+e.height);o>0&&2e4>o&&(i.style.height=o+"px"),u(i)}})}}),new MutationObserver(function(){a(),setTimeout(a,400)}).observe(document.documentElement,{attributes:!0,attributeFilter:["data-theme"]}),r.addEventListener&&r.addEventListener("change",a)})()
</script>
```

### La geografia del rifiuto

```html
<iframe src="https://antoniodelprete10-cloud.github.io/parole-potere/mappa/" width="100%" height="600" frameborder="0" scrolling="no" title="La geografia del rifiuto"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var n="https://antoniodelprete10-cloud.github.io",r=window.matchMedia("(prefers-color-scheme: dark)");function d(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(t){return(t.getAttribute("src")||"").indexOf(n+"/")===0})}function c(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:r.matches?"dark":"light"}function s(t){for(;t&&t.nodeType===1;t=t.parentElement){var e=getComputedStyle(t).backgroundColor;if(e&&e!=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(e))return e}return null}function u(t){try{t.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:c(),bg:s(t.parentElement)},n)}catch{}}function a(){d().forEach(u)}window.addEventListener("message",function(t){if(t.origin===n){var e=t.data;!e||e.sentinel!=="radar-qn"||e.type!=="height"||d().forEach(function(i){if(i.contentWindow===t.source){var o=Math.ceil(+e.height);o>0&&2e4>o&&(i.style.height=o+"px"),u(i)}})}}),new MutationObserver(function(){a(),setTimeout(a,400)}).observe(document.documentElement,{attributes:!0,attributeFilter:["data-theme"]}),r.addEventListener&&r.addEventListener("change",a)})()
</script>
```

### Quasi tutti studiano inglese

```html
<iframe src="https://antoniodelprete10-cloud.github.io/parole-potere/numerone/" width="100%" height="400" frameborder="0" scrolling="no" title="Quasi tutti studiano inglese"></iframe>
<script>
(function(){if(window.__radarQNv2)return;window.__radarQNv2=1;var n="https://antoniodelprete10-cloud.github.io",r=window.matchMedia("(prefers-color-scheme: dark)");function d(){return Array.prototype.filter.call(document.getElementsByTagName("iframe"),function(t){return(t.getAttribute("src")||"").indexOf(n+"/")===0})}function c(){var t=document.documentElement.getAttribute("data-theme");return t==="dark"||t==="light"?t:r.matches?"dark":"light"}function s(t){for(;t&&t.nodeType===1;t=t.parentElement){var e=getComputedStyle(t).backgroundColor;if(e&&e!=="transparent"&&!/rgba\([^)]*,\s*0\)$/.test(e))return e}return null}function u(t){try{t.contentWindow.postMessage({sentinel:"radar-qn",type:"theme",theme:c(),bg:s(t.parentElement)},n)}catch{}}function a(){d().forEach(u)}window.addEventListener("message",function(t){if(t.origin===n){var e=t.data;!e||e.sentinel!=="radar-qn"||e.type!=="height"||d().forEach(function(i){if(i.contentWindow===t.source){var o=Math.ceil(+e.height);o>0&&2e4>o&&(i.style.height=o+"px"),u(i)}})}}),new MutationObserver(function(){a(),setTimeout(a,400)}).observe(document.documentElement,{attributes:!0,attributeFilter:["data-theme"]}),r.addEventListener&&r.addEventListener("change",a)})()
</script>
```
