## Linters
Linters worden gebruikt om source codes te analyseren om zo programmeer errors, bugs en constructies te verbeteren.
Het is een tool die jouw code scant en zo issues vindt of inconsistente code. Je kan instellingen meegeven aan linters en hij zal deze instellingen toepassen over jouw code en zorgt zo voor consistente code.
Hier een voorbeeld:

```json
{
    "env": {
        "browser": true,
        "commonjs": true,
        "es2021": true
    },
    "extends": "eslint:recommended",
    "parserOptions": {
        "ecmaVersion": 12
    },
    "rules": {
        "semi": ["error", "always"],
        "quotes": ["error", "double"],
        "camelcase": ["error", { "properties": "always" }],
        "block-spacing": ["error", "always"],
        "comma-spacing": ["error", { "before": false, "after": true }],
        "no-mixed-spaces-and-tabs": ["error", "smart-tabs"]
    }
}
```




# Formatters
Veel code editors bieden formatters aan en hiermee zorg je ervoor dat je een consistente opbouw hebt van je code. Het let tevens ook op onnodige tekens en verwijderd deze. Zodoende wordt het een stuk strakker en is je code een stuk schoner & overzichtelijker. Ik gebruik Atom en hier heb je een package genaamd atom-beautify. Deze kan je installeren en dan activeren op welke pagina je wilt en haalt hiermee overbodige tekens weg. 