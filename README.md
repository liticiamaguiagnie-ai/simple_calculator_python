# simple_calculator_python
einfache_rechner_Anzendung in Python
Dieses Projekt ist eine einfache Rechner-Anwendung, die den Benutzer auffordert, zwei Zahlen einzugeben.
Die Anwendung berechnet dann : Addition, Subtraktion, Multiplikation, Division, Modulo und Potenzierung.
Alle Ergebnisse werden anschlieβend angezeigt.
    nombre1 = float(input("\nPremier nombre : "))
    nombre2 = float(input("Deuxième nombre : "))
    print(f"\n + Addition : {nombre1} + {nombre2} = {nombre1 + nombre2}")
    print(f"\n - Soustraction : {nombre1} - {nombre2} = {nombre1 - nombre2}")
    print(f"\n ✖️ Multiplication : {nombre1} * {nombre2} = {nombre1 * nombre2}")
    print(f"\n ➗ Division : {nombre1} / {nombre2} = {nombre1 / nombre2}")
    print(f"\n% Modulo : {nombre1} % {nombre2} = {nombre1 % nombre2}")
    print(f"\n🔢 Puissance : {nombre1} ** {nombre2} = {nombre1 ** nombre2}")
