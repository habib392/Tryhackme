# Introduction

### Room Ka Core Idea

SQL databases (tables, rows, SQL queries) ki tarah NoSQL databases (jaise **MongoDB**) bhi data store karte hain, lekin unka structure aksar document/key-value ya JSON-style hota hai. Injection ka bunyadi usool wahi rehta hai: agar user input query ya filter logic ke andar bina sahi validation ke jata hai, to attacker query ka behavior badal sakta hai.

### Prerequisites Kyun Zaroori Hain?

* **Burp Suite (Basics, Repeater, Intruder):** Requests intercept karne, payloads edit karne, aur auth bypass ya blind extraction ke liye automation/brute-force test karne ke liye.
* **SQL Injection:** Mental model samajhne ke liye—auth bypass, boolean/blind logic, aur data leak ke patterns yahan bhi kaam aate hain, bas syntax aur operators badal jate hain.

### Learning Objectives — Kya Seekhne Ko Milega

1. **NoSQL Kya Hai:** Relational SQL aur non-relational databases ke darmiyan farq.
2. **Working & Interface:** Data kaise store hota hai (documents/collections) aur app backend (aksar Node.js/JS ya APIs) us se kaise baat karta hai.
3. **Attack Types:** Syntax/query injection, operator injection (jaise MongoDB comparison/logical operators), aur blind/boolean-based techniques.
4. **Practical Exploitation:** Login bypass, data enumeration, aur lab flags nikalna.

### Practical Study Tip

TryHackMe ke challenges karte waqt pehle **content-type aur parameter format** check karo (JSON body vs form/query params), kyunki operator injection aksar tab click karta hai jab backend input ko raw object ya query filter ki tarah parse kar raha ho. Apne PortSwigger wale notes ke saath compare karoge to fark jaldi baith jayega.
