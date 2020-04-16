# Stocks!

## Dag 1
Jag har jobbat på inloggnings och användar databasen. Det har gått bra, allt funkar som det ska! Jag har haft lite små problem som att `[]` inte är `nil`. Nästa vecka tänker jag jobba vidare och skissa upp diagram.

## Dag 2
Jag har jobbat med mitt ER-diagram och gjort fördigt för mig hur tabeller ska se ut men även vilka relationstabeller som behöver finnas. Jag har skrivigt dokumentation. Projektets CRUD interface börjades på och därmed filstrukturen. Jag har gjort klart inlogg och sessioner men även förbättrat error meddelanden.

## Dag 3
Jag har arbetat med att hjälpa andra personer under lektionen. Jag har även jobbar med att få in fler restful routes i mitt projekt. Jag har skapat en relationstabell där jag håller koll på vem som äger vikeln aktie och hur mycket av den dem äger. Jag hade lite svårigheter med att ge namn till routes och förstå hur jag effektivt och snyggt skulle jobba med relationstabellen. Nästa lektion ska jag jobba med försäljning och skapande av aktier.

## Dag 4
Jag har inte hunnit arbeta speciellt mycket under lektionen då jag hjälpt andra och haft problem med "before" block. När jag började kolla om användare var inloggade i before blocket så började webbläsaren hamna i en oändlig loop när den redirecta till `/error`. Detta borde gå att lösa i framtiden, men hade inte tid att göra det idag. Jag har dokumenterat sidan med filstruktur m.m..

## Dag 5
Jag flyttade en del av databas hanteringen till model.rb för att göra koden snyggare och enklare att arbeta med. Detta gjorde jag efter MVC principen.

## Dag 6
Jag har nu flyttat ut alla sql queries och databas hantering till model.rb vilket gjort så min kod följer DRY (Don't Repeat Yourself) principerna mycket bättre, vilket är den stora poängen men MVC principen. Jag har också jobbat på mitt CRUD interface för att skapa lite mer interaktion i databaserna. 