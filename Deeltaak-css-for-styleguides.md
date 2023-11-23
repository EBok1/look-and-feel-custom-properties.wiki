Tijdens deze deeltaak hebben we geleerd over custom properties. <br>
Ik heb een aantal custom properties toegepast in mijn code. <br> 
Bij de eerste krijgen alle html elementen een maximale breedte van 35em als deze wordt gebruikt. Ik heb dit toegepast op alle p elementen. <br>
Bij de tweede krijgen alle html elementen een whitespace van 0.5em als deze wordt gebruikt. Ik heb dit toegepast de padding van alle h2 elementen. <br>
Bij de derde krijgen alle html elementen een bepaalde lettertype als deze wordt gebruikt. Ik heb dit toegepast op alle code elementen. <br>
Bij de vierde krijgen net zoals bij nummer 3 alle html elementen een bepaalde lettertype als deze wordt gebruikt. Ik heb dit toegepast op de font-family. 

***

Toegepaste properties:

1. ` --p-width: 35em;` 

`p { max-width: var(--p-width); }`<br> <br>


2. ` --ws: .5em; ` 

`section h2 { padding-bottom:var(--ws); }` <br> <br> 

  
 ` /* font properties */` 

3. ` --code-font: "Source Code Pro", monospace;`

`code { font-family: var(--code-font); }` <br> <br>


4. ` --primary-font: "Avenir-roman", "Montserrat", "Poppins", sans-serif;` 

` font-family: var(--primary-font);`<br> <br>

***

Properties die al in code stonden:
- ` --body-color: #e4e9f7;`
- `--primary-color: #fff;`
- `--accent-color: #ff0000;`
- `--accent-color-light: #f6f5ff;`
- `--text-color: #707070;`
- `--selection-color: #000;` <br> <br>

- `--border: 0.1rem solid rgba(0, 0, 0, 0.1);`
- `--border-hover: 0.1rem solid var(--black);`
- `--box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.1);`
