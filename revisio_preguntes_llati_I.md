# Revisió de preguntes de Trivial — Llatí I, unitats 1-4

He revisat una per una les 200 preguntes (`q/llati_U1.json` … `q/llati_U4.json`). Per a cada una he comprovat la resposta, els distractors, si l'enunciat és ambigu, les formes llatines, el valencià, l'explicació i si l'enunciat delata la resposta. Les he contrastades amb el text de la unitat, les taules del llibre i `llati_frases_traduides.json`. Després de cada canvi he passat `check.py`, i els quatre fitxers ixen OK (50 preguntes cadascun: 10 hist, 10 civ, 10 gram, 10 lex i 10 text).

## Canvis

### Unitat 1
| # | Pregunta (abreujada) | Problema | Què he fet |
|---|---|---|---|
| 17 | En quin grup de llengües romàniques s'inclou el romanés? | L'explicació deia que el romanés és «l'única llengua del grup balcanoromànic». És discutible: també n'hi ha l'arrumanés, el meglenoromanés i l'istroromanés. | He reformulat `x`: «En la taula de llengües romàniques del llibre, el romanés és la llengua que representa el grup balcanoromànic». |
| 22 | Quantes lletres tenia l'abecedari que van desenrotllar els romans? | El distractor «21» es pot defendre: l'alfabet llatí arcaic tenia 21 lletres, i la Y i la Z s'hi van afegir al s. I aC. | He canviat «21» per «27» i he precisat l'enunciat («Segons el llibre, de quantes lletres constava l'abecedari llatí…»). |
| 31 | De quin cas procedixen els substantius i adjectius del valencià? | Tal com estava redactada, no admetia cap excepció, i n'hi ha que vénen del nominatiu (Déu, sor…). | He afegit «en general» a l'enunciat. |
| 33 | Com s'anomena la pèrdua d'un o més sons al final de la paraula? | Hi havia una falta en un distractor: «Aferesi». La forma normativa és **afèresi**. | L'he corregit a «Afèresi». |

### Unitat 2
| # | Pregunta (abreujada) | Problema | Què he fet |
|---|---|---|---|
| 12 | Quina família es vinculava amb Venus a través de Iulus? | L'enunciat regalava la resposta: Iulus → família Júlia. | L'he reformulat: «…a través del fill d'Enees». |
| 16 | Com era el càrrec de rei en la Roma monàrquica? | El distractor «Compartit entre dos reis» es podia discutir: segons la llegenda, Ròmul va regnar conjuntament amb el sabí Titus Taci. | L'he substituït per «Elegit per cinc anys». |
| 26 | A quina conjugació pertany capio, capere? | El distractor «3a» es podia defendre, perquè la 3a mixta és un subtipus de la 3a i el diccionari les marca totes dues amb un 3. | L'he substituït per «1a». |
| 30, 31, 34 | Pròtesi / e- d'escut / episcopum > bisbe | Hi havia «Aferesi» / «L'aferesi» en les opcions i en l'explicació de la 34. | Ho he corregit a «Afèresi» / «L'afèresi». |

### Unitat 3
| # | Pregunta (abreujada) | Problema | Què he fet |
|---|---|---|---|
| 21 | Vocatiu singular de populus | L'explicació donava la regla com si fóra absoluta: «els masculins en -us fan el vocatiu en -e». Hi ha excepcions: filius → fili. | He afegit «de la 2a declinació» i «en general». |
| 32 | Procés pel qual un diftong es reduïx a una vocal | Hi havia «Aferesi» en un distractor. | L'he corregit a «Afèresi». |
| 42 | Per què s'enfada Quint amb Marc a l'hort? | El distractor «Marc li trenca una rosa» s'acostava massa a l'episodi de la rosa que Júlia dona a Quint i que Marc arrabassa. Es podia confondre. | L'he substituït per «Marc li llança una pedra». |
| 43 | Quin esclau envia Emília a buscar Juli? | Amb «Quin esclau», els distractors Sira i Dèlia (esclaves) quedaven descartats pel gènere. | Enunciat nou: «Quin servent o serventa envia Emília a buscar Juli a Túsculum?». |

### Unitat 4
No he hi he fet cap canvi. Les 50 preguntes són correctes, amb distractors falsos i formes que coincidixen amb les taules del llibre (3a declinació, futur imperfet, sum). He mirat amb atenció la #8 (Edicte de Milà): l'edicte el van acordar Constantí i Licini, però Licini no hi apareix com a opció, i la pregunta queda amb una sola resposta correcta.

## Possible errata del llibre (no incorporada)
- El llibre escriu sempre **«aferesi»** (U2, Regla 4, i també en la U8: «aferesi de la h-»). La forma normativa (AVL/DIEC) és **«afèresi»**, igual que «pròtesi» o «apòcope». En les preguntes he usat la forma correcta. Les cites `src` copien el llibre tal com està.

## Recompte
- Preguntes revisades: **200** (4 unitats × 50).
- Preguntes modificades: **15** (U1: 4, U2: 6, U3: 4, U4: 0). Totes s'han pogut arreglar sense substituir-les.
  - Distractor defensable o massa pròxim: 4 (U1 #22, U2 #16, U2 #26, U3 #42)
  - Enunciat que delatava la resposta: 2 (U2 #12, U3 #43)
  - Enunciat o explicació massa absoluts: 3 (U1 #17, U1 #31, U3 #21)
  - Ortografia, «afèresi»: 6 (U1 #33, U2 #30, #31, #34, U3 #32)
- Preguntes substituïdes: 0.
# Revisió de preguntes — Llatí, unitats 5-9

He revisat una per una les 250 preguntes (`q/llati_U5.json` … `q/llati_U9.json`) contrastant-les amb el text de cada unitat, les taules del llibre i `llati_frases_traduides.json`. Després de cada canvi he executat `check.py`, i els cinc fitxers donen OK. Els recomptes per categoria no han canviat i totes les cites `src` continuen sent literals.

## Canvis

### Unitat 5
| # | Pregunta (abreujada) | Problema | Què he fet |
|---|---|---|---|
| 14 | D'on procedia la major part dels esclaus? | El distractor «Del naixement en esclavitud» és defensable: en època imperial els *vernae* van ser probablement la font principal. | L'he substituït per «De l'esclavitud per deutes», que és clarament fals. |
| 24 | Nominatiu femení de acer… | Faltava l'apòstrof: «de acer». | Ara diu «d'acer». |
| 29 | Persona en què es diferencien el futur perfet i el perfet de subjuntiu | L'explicació deia «difereixen», una forma que no és de la varietat del llibre. | Ara diu «es diferencien» i indica quin temps és cada forma. |
| 31 | Què dona la geminada -LL- (bellum > bell)? | L'exemple de l'enunciat regalava la resposta (bell, amb ll). | He tret l'exemple: «Segons el llibre, quin so dona…». |
| 38 | Raonament que «parteix» dels fets | «Parteix» no és correcte amb el sentit de 'tindre com a punt de partida'. La forma és del llibre, però la cita queda intacta. | Ara diu «el raonament basat en els fets ja observats». |
| 44 | «Amb què amenaça Juli Davus…» | Construcció forçada («amenaçar amb» + infinitiu, sense preposició davant de Davus). | Ara diu «Quin càstig promet Juli a Davus…?», amb les opcions en infinitiu. |
| 49 | Què fa Hèrcules amb la pell? | El distractor deia «L'ofereix», que no és la forma de València. | Ara diu «L'oferix». |

### Unitat 6
| # | Pregunta | Problema | Què he fet |
|---|---|---|---|
| 21 | Genitiu plural de exercitus | Faltava l'apòstrof. | Ara diu «d'exercitus». |
| 31 | Consonant epentètica en cameram > camra > cambra | Comparar camra i cambra regalava la resposta (b). | L'he reformulada: «Quina d'estes paraules conté una consonant epentètica?» → cambra / comte / poble / set. Tots els distractors són formes del llibre sense epèntesi. |
| 35 | Prefix oposat a INTRA- (intramurs / extramurs) | L'enunciat contenia «extramurs», que delatava EXTRA-. | He tret «extramurs». |
| 38 | Ex aequo | «comparteixen» → «compartixen». L'explicació deia «de aequus». | Ara diu «compartixen» i «d'aequus». |
| 45 | Tradueix «Pater Marcum in aquam Quintum pepulisse scit» | El distractor «Quint va espentar Marc» és gramaticalment possible: amb acusatiu + infinitiu i dos acusatius, la frase aïllada és ambigua. | L'he substituït per «Marc espenta Quint» (error de temps: present en lloc d'anterioritat). |

### Unitat 7
| # | Pregunta | Problema | Què he fet |
|---|---|---|---|
| 23 | Genitiu singular de hic | Faltava l'apòstrof. | Ara diu «d'hic». |
| 24 | Nom. neutre de ille | Faltava l'apòstrof. A l'explicació, «tret de la declinació pronominal» es podia llegir com 'excepte'. | Ara diu «d'ille», i l'explicació parla d'un «tret propi de la declinació pronominal». |
| 44 | «Hae alae te in caelum portābunt» | A l'explicació, «Hae és de hic». | Ara diu «Hae és el nom. pl. femení d'hic». |

### Unitat 8
| # | Pregunta | Problema | Què he fet |
|---|---|---|---|
| 20 | Genitiu singular del relatiu | El distractor «quorum» no portava el macró, a diferència de la taula del llibre. | Ara diu «quōrum». |
| 41 | Què talla Marc… mentre «persegueix» Quint | La forma no és de la varietat del llibre. | Ara diu «perseguix». |
| 44 | «Puer qui non paret, punīri debet» | El distractor «que no apareix» és defensable, perquè *pareo* també significa 'aparéixer'. | L'he substituït per «havia de ser castigat» (error de temps). |
| 45 | «Tunica, quam Quintus gerit, gladio rupta est» | El distractor «és estripada» es pot llegir com a estat resultant (valor de *rupta est*). | L'he substituït per «Les túniques… van ser estripades» (error de nombre). He tret el punt final de les quatre opcions per a uniformar-les. |

### Unitat 9
| # | Pregunta | Problema | Què he fet |
|---|---|---|---|
| 11 | Capital dels edetans | «Edetans» → «Edeta»: regalava la resposta. | Ara diu «Quina ciutat actual correspon a Edeta, la capital dels edetans?», amb les opcions Llíria / Elx / Sagunt / Xàtiva. |
| 26 | Valor de cum «quan» va amb indicatiu | El «quan» de l'enunciat coincidia amb la resposta («Temporal: quan»). | Ara diu «cum construïda amb indicatiu». |
| 31 | Paraula que ve de vocitum | El distractor «vuit» és també una variant gràfica antiga o dialectal de «buit». | L'he substituït per «veí». |
| 49 | Què va prometre Venus «si la triava la més bella» | «Bella» repetia la paraula clau de la resposta. | Ara diu «si li donava la poma d'or». |

## Observacions sobre el llibre (no he fet que cap pregunta en depenga)
- U5, Llatinismes: «superāvit … perfet d'indicatiu de supersum». És una errata: és el perfet de *supero* (el de *supersum* és *superfui*). Cap pregunta ho pregunta.
- U5: «Raonament que parteix dels fets»; caldria «part».
- U6: «Cornèlia, mare dels Grac»; caldria «Gracs».
- U6: diu que els combats de gladiadors es van prohibir «definitivament al segle V». És la datació habitual, però es discutix. La pregunta U6-3 la manté perquè cap distractor (s. I dC, II aC, III) és defensable.
- U8, quòrum: «prové de la fórmula anglesa *quorum praesentia sufficit*». És discutible (ve del llatí jurídic usat a Anglaterra). Cap pregunta en depén.
- U5: diu que la majoria dels esclaus procedia de la guerra, sense precisar l'època. Per això he canviat el distractor de U5-14.

## Recompte
- Preguntes revisades: **250** (50 per unitat).
- Preguntes modificades: **23** (U5: 7 · U6: 5 · U7: 3 · U8: 4 · U9: 4). Cap ha calgut substituir-la sencera. Per tipus (U7-24 compta en dos tipus):
  - Distractors defensables o ambigus substituïts: 6 (U5-14, U6-45, U8-44, U8-45, U9-31; i U6-31, reformulada)
  - Enunciats que regalaven la resposta: 5 (U5-31, U6-35, U9-11, U9-26, U9-49)
  - Valencià (formes incoatives, apòstrofs, construccions): 10 (U5-24, U5-38, U5-44, U5-49, U6-21, U6-38, U7-23, U7-24, U8-41; i l'explicació d'U5-29)
  - Explicacions precisades: 2 (U7-24, U7-44)
  - Macró: 1 (U8-20)
