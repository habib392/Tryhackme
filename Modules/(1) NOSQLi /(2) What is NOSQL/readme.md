**NoSQL Kya Hai**

NoSQL injection ke baray mein seekhne se pehle, aaiye pehle dekhte hain ke NoSQL databases kaise kaam karte hain. Is room mein hum MongoDB par focus karenge. Agarche doosre NoSQL solutions bhi maujood hain, lekin MongoDB mein injection attacks ke usool kisi bhi NoSQL database par laagu kiye ja sakte hain.

**MongoDB**

MySQL, MariaDB, ya PostgreSQL ki tarah, MongoDB bhi aik aur database hai jahan aap data ko aik tarteeb-waar (ordered) tareeqay se store kar sakte hain. MongoDB aapko data ke chhotay hisson (subsets) ko tez aur munazzam (structured) shakal mein wapas nikalne (retrieve karne) ki sahulat deta hai. Agar aap relational databases se waqif hain, to aap samajh sakte hain ke MongoDB bhi kisi bhi doosre database ki tarah hi kaam karta hai. Sab se bara farq yeh hai ke maloomat tables mein store nahi hotin balkay documents mein hoti hain.

Aap in documents ko aik saada dictionary structure ke taur par samajh sakte hain jahan key-value pairs store hotay hain. Aik tarah se yeh bilkul waisay hi hain jinhein aap aik traditional relational database mein record kehte hain, bas maloomat ko store karne ka tareeqa mukhtalif hota hai. Misal ke taur par, farz karein hum HR department ke liye aik web application bana rahe hain, aur hum employees ki bunyadi maloomat store karna chahte hain. To phir aap har employee ke liye aik document banayenge jis mein data kuch is format mein nazar aayega:

```json
{"_id" : ObjectId("5f077332de2cdf808d26cd74"), "username" : "lphillips", "first_name" : "Logan", "last_name" : "Phillips", "age" : "65", "email" : "lphillips@example.com" }

```

Jaisa ke aap dekh sakte hain, MongoDB mein documents aik associative array mein store hotay hain jin mein fields ki koi mutayyan tadad nahi hoti (arbitrary number of fields).

MongoDB aapko aik jaisa kaam karne wale mukhtalif documents ko aik baray hierarchy structure mein ikatha karne ki ijazat deta hai jinhein tanzeemi maqasid (organizational purposes) ke liye collections kaha jata hai. Collections relational databases mein tables ke barabar (equivalent) hotay hain. Apni HR wali misal ko jari rakhte hue, tamam employees ke documents ko sahulat ke saath "people" naam ki aik collection mein group kiya jayega jaisa ke neeche diye gaye diagram mein dikhaya gaya hai.

Aakhir mein kai collections ko databases mein group kiya jata hai, jo ke MongoDB mein sab se baray darjay (highest hierarchical) ka element hai. Relational databases mein database ka concept tables ko aik saath group karta hai. MongoDB mein yeh related collections ko group karta hai.

**Database Se Query Karna**

Kisi bhi doosre database ki tarah, database se maloomat nikalne ke liye aik khaas zuban istemal hoti hai. Jis tarah relational databases SQL ki koi na koi qism istemal karte hain, usi tarah non-relational databases jaise ke MongoDB, NoSQL istemal karte hain. Aam alfaz mein, NoSQL se murad database se query karne ka koi bhi aisa tareeqa hai jo SQL nahi hai, jis ka matlab hai ke yeh istemal hone wale database ke mutabiq mukhtalif ho sakta hai.

MongoDB ke saath, queries aik structured associative array istemal karti hain jis mein maloomat ko filter karne ke liye poori ki jane wali sharaait (criteria) ke groups hotay hain. Yeh filters SQL mein `WHERE` clause jaisi sahulat dete hain aur zaroorat parne par complex queries banane ke liye operators ki sahulat faraham karte hain.

NoSQL queries ko behtar tareeqay se samajhne ke liye, aaiye is baat se shuru karte hain ke hamare paas aik database hai jis mein "people" naam ki aik collection hai aur us mein neeche diye gaye teen documents maujood hain:

Agar hum aik aisa filter banana chahte hain jis se sirf woh documents wapas aayen jahan `last_name` "Sandler" ho, to hamara filter kuch is tarah dikhega:

```php
['last_name' => 'Sandler']

```

Nateeje ke taur par, yeh query sirf doosra document wapas layegi.

Agar hum un documents ko filter karna chahte hain jahan gender male ho, aur `last_name` Phillips ho, to hamare paas neeche diya gaya filter hoga:

```php
['gender' => 'male', 'last_name' => 'Phillips']

```

Yeh sirf pehla document wapas layega.

Agar hum un tamam documents ko nikalna chahte hain jahan age 50 se kam ho, to hum neeche diya gaya filter istemal kar sakte hain:

```php
['age' => ['$lt'=>'50']]

```

Yeh doosra aur teesra document wapas layega. Ghaur karein ke hum aik nested array mein `$lt` operator istemal kar rahe hain. Operators conditions ko nest kar ke zyada complex filters banane ki ijazat dete hain. Mumkina operators ka mukammal reference neeche diye gaye link par mil sakta hai:

MongoDB Operator Reference
