
# Finální projekt č. 2 – Testování Students API

Tento projekt je zaměřen na testování REST-API aplikace pro správu studentů a ověřování datové integrity v relační databázi.

## 👤 Základní informace
*   **Autor:** Miroslav Slouka
*   **Datum:** 23. 3. 2026
*   **Organizace:** Engeto

## 🛠 Technické parametry projektu
*   **Host:** `test-app.engeto.cz`
*   **Port:** `5433`
*   **Databázové schéma:** `students`
*   **API dokumentace:** [https://test-app.engeto.cz](https://test-app.engeto.cz)

## 📋 Přehled testování
V rámci projektu bylo provedeno celkem 14 testovacích scénářů (TC-01 až TC-14), které pokrývaly následující oblasti:
*   **Autentizace:** Přihlašování uživatelů a validace tokenů.
*   **Čtení dat (GET):** Získávání detailů studentů dle ID a ošetření neexistujících záznamů.
*   **Vytváření (POST):** Validace povinných polí, unikátnosti e-mailů a formátů dat.
*   **Aktualizace (PUT):** Částečné úpravy existujících studentů.
*   **Mazání (DELETE):** Odstraňování záznamů.

Všechny operace byly paralelně ověřovány v databázi pomocí nástroje **DBeaver** pro potvrzení správnosti provedených změn.

## ⚠️ Přehled kritických chyb (Bug Report)
Během exekuce testů bylo identifikováno několik závažných nedostatků:


| ID Testu | Popis chyby | Závažnost |
| :--- | :--- | :---: |
| **TC-04/14** | Vyhledání/smazání neexistujícího ID vrací `500 Internal Error` místo `404`. | 5 |
| **TC-06** | Hodnota `zip_code` se neukládá do databáze. | 5 |
| **TC-08** | Chybějící validace e-mailu – do DB lze vložit neplatný formát. | 5 |
| **TC-10** | Při aktualizaci e-mailu dochází k samovolné změně příznaku `isEuCitizen`. | 5 |
| **TC-13** | API hlásí úspěšné smazání, ale záznam v databázi zůstává (příkaz se neprovedl). | 5 |
| **TC-03** | Pole `zip_code` zcela chybí v odpovědi API. | 1 |

## 📁 Struktura dokumentu
1.  **Zadání:** Cíle projektu a přístupové údaje.
2.  **Testovací scénáře:** Definice kroků a očekávaných výsledků.
3.  **Exekuce testů:** Dokumentace skutečných výsledků a JSON odpovědí.
4.  **Bug Report:** Souhrnná tabulka nalezených chyb a jejich prioritizace.
