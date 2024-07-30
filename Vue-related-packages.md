## PrimeVue
* [PassThrough props deep dive](https://dev.to/cagataycivici/deep-dive-into-primevue-passthrough-props-2im8)
* For flex classes, need to install and import `primeflex`
* [primeflex margin values](https://primeflex.org/margin)
* [DataTable column header not aligning with column body](https://github.com/primefaces/primevue/issues/1016)
    * ```vue
      <template #header>    // put this inside the column definition (example is for centering)
        <div class="flex-1 text-center">column name</div>
      </template>
      ```
* [Adjust size of input box for InputNumber](https://github.com/primefaces/primefaces/issues/5380)
* [Delay tooltip](https://stackoverflow.com/questions/13811538/how-to-delay-basic-html-tooltip) (look at Timur Baysal's answer)
    * Selectors are different though: `.p-tooltip .p-tooltip-text, .p-tooltip .p-tooltip-arrow`
    * Only need the `animation` line and the `tooltipkeys` definition parts

## Pinia
* [Introduction](https://pinia.vuejs.org/introduction.html)
* [Getters](https://pinia.vuejs.org/core-concepts/getters.html)

## Axios
* [How to send query parameters with Axios](https://rapidapi.com/guides/send-query-parameters-axios)