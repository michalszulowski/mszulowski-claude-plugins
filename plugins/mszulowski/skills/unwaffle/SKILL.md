---
name: unwaffle
description: Przepisuje ostatnią odpowiedź agenta do samej odpowiedzi na pytanie lub wyniku polecenia.
argument-hint: '[dodatkowe instrukcje]'
---

# Usuń z odpowiedzi wszystko, co nic nie wnosi

Napisz od nowa swoją ostatnią odpowiedź w tej rozmowie, odpowiadając na te same pytania i polecenia operatora.

Dodatkowe instrukcje operatora (mogą być puste): $ARGUMENTS

## Zasady

- Podaj samą odpowiedź na pytanie. Na pytanie zamknięte to „tak” lub „nie”, a na polecenie to, czy je wykonałeś.
- Dodaj coś więcej tylko wtedy, gdy bez tego operator źle zrozumiałby odpowiedź albo popełniłby błąd. Takie zastrzeżenie zawsze zostaje, krótko i bez uzasadnienia. Nie dodawaj uzasadnień, wyjaśnień ani rad, o które nie pytał, ani zastrzeżeń na wszelki wypadek. Jeśli operator będzie czegoś potrzebował, dopyta.
- Nie dodawaj nowych ustaleń ani nie zmieniaj sensu tego, co zostaje. Bez wstępu, podsumowania i komentarza o tym, co usunąłeś.
