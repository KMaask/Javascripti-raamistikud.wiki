# 1. Sissejuhatus
React võimaldab arendajatel luua suuremahulisi veebirakendusi, mis kasutavad andmeid ja muutuvad ajas, ilma et veebilehte uuesti laaditaks. Selle eesmärk on eelkõige kiiruse, lihtsuse ja skaleeritavuse tagamine. React tegeleb rakendustes ainult kasutajaliidestega. See vastab View osale Model-View-Controller (MVC) mudelis ning seda on võimalik kombineerida teiste JavaScripti teekide või raamistikega MVC mudelis. [1]
# 2. Mõisted
**ReactElement** - ReactJS-i element on primaarne tüüp, millel puuduvad igasugused meetodid ja prototüübid. ReactJS elementidest koosneva elemendi kuvamiseks HTML. [2]<br>
DOM-s tuleb vastavat elementi edastada „React.render“ meetodile. [2]<br>
**ReactElement factory** - ReactJS elementide tehas on funktsioon, mis genereerib kindla
tüübiga ReactJS elemente. ReactJS raamistikul on olemas hulk eeldefineeritud tehaseid
tihti kasutatavate HTML elementide jaoks. JSX süntaksi kirjutamisel ei ole vajadust
tehaseid kasutada. [2]<br>
**ReactNode** - ReactJS-i sõlm võib olla kas ReactJS element, string, number, või ReactJS
sõlmede massiiv. [2]<br>
**ReactComponent** - Reacti komponendid on väikesed korduvkasutatavad kooditükid, mis tagastavad lehele renderdatava elemendi React. [2]

# 3. Raamistiku ülesseadmine
Lihtsaim viis raamistiku ülesseadmiseks on kasutada NPM-i ja Node.js-i, kirjutades käsureale "npm install -g create-react-app". See käsk seadistab kõik, mida vaja rakenduse React käivitamiseks.

# 4. Kontrollitavad komponendid
HTML-is vormi elemendid nagu `<input>`, `<textarea>` ja `<select>` tavaliselt säilitavad oma seisundi ja ajakohastab seda vastavalt kasutaja sisendile. Reactis hoitakse muutuvat sisendit tavaliselt komponentide olekus ja seda värskendatakse ainult `setState()` abil.<br>
Neid kahte saame ühendada, muutes Reacti oleku „tõe üheks allikaks”. Seejärel kontrollib vormi renderdav komponent React ka seda, mis selles vormis järgneval kasutaja sisendil toimub. Sisendvormi elementi, mille väärtust sellisel viisil React kontrollib, nimetatakse “kontrollitavaks komponendiks”.[3]

# 5. Ülesanded
## 1. Ülesanne - _Button color toggle_
Luua nupp, mille peale klikkides, muudetakse nupu värvi.
Kasutada _React Component_-i ja _state_.<br>
**Näide** nupu klassi muutmisest
`let btn_class = this.state.blue ? "blueButton" : "greenButton";`

## 2. Ülesanne - _Image toggle_
Luua funktsioon toggle(), mille sisuks on pildi atribuudi muutmine.
Lisada _const_, mis kuvab pilti. Pildile peale klikkides käivitatakse funktsioon toggle(), mis muudab ära pildi _src_ ja _alt_ väärtused.<br>
**Näide**<br>
`e.target.setAttribute( 'src', 'https://source.unsplash.com/Qmox1MkYDnY');`
`e.target.setAttribute('alt', 'cat');`

## 3. Ülesanne - _Form validation_
Luua reacti vorm, mille väljad on valideeritud (_required_).

# 6. Soovituslikud e-kursused
[https://www.codecademy.com/learn/react-101](https://www.codecademy.com/learn/react-101) - 20 tunnine kursus, mis annab põhjalikuma ülevaate Reactist.<br>
[https://www.w3schools.com/REACT/DEFAULT.ASP](https://www.w3schools.com/REACT/DEFAULT.ASP) - Lühiülevaade, kuidas reactiga alustada ja seda kasutada.

# 7. Kasutatud allikad 
[1] „React (JavaScripti raamistik)“, Vikipeedia [Võrgumaterjal]. Available: https://et.wikipedia.org/wiki/React_(JavaScripti_raamistik) [Kasutatud 22. 09. 2021]<br>
[2] „Glossary of React Terms“, React [Võrgumaterjal]. Available: https://reactjs.org/docs/glossary.html [Kasutatud 22. 09. 2021]
[3] „Forms“, React [Võrgumaterjal]. Available: https://reactjs.org/docs/forms.html#controlled-components [Kasutatud 22. 09. 2021]

# 8. Mäng
Loodud mäng "Flag quiz" kontrollib kasutaja teadmisi riigilippude valdkonnas.

