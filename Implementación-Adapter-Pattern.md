Tomemos nuestro ejemplo de conversor de moneda e impleméntelo usando el lenguaje Kotlin y el adaptador de objetos

Aquí la interfaz de conversión de moneda (Targert) y su subclase CurrencyToDollarConverter

`interface CurrencyConverter{`
    `fun convertCurrency(countryName: String)`
`}`

`class CurrencyToDollarConverter: CurrencyConverter{`
    `override fun convertCurrency(countryName: String) {`
        `console.log("Dollar Currency")`
    `}`
`}`