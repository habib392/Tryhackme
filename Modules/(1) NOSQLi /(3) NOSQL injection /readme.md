Sab se pehle, Lab Machine start karne ke liye is task ke top par **Start Lab Machine** button dabayein. Aap AttackBox ya apni VPN connection ke zariye VM ko access kar sakte hain. Jab machine tayyar ho jaye, to exercise shuru karne ke liye `http://MACHINE_IP` par jayein.

**Injection to Injection Hi Hai**

Agarche NoSQL Injection ke baray mein sochna mushkil lag sakta hai, lekin jab hum injection attacks ko unki asal bunyad tak nichor lete hain, to hum SQL Injection aur NoSQL Injection ke darmiyan mushabehat (similarities) samajh sakte hain.

Injection attack ki asal wajah yeh hai ke ghair-muatabar (untrusted) user input ka kisi command mein ghalat tareeqay se jora jana (improper concatenation) attacker ko khud command badalne ka mauqa de sakta hai. SQL injection mein, sab se aam tareeqa aik single ya double quote inject karna hai, jo mojooda data concatenation ko khatam karta hai aur attacker ko query modify karne deta hai. Yahi tareeqa NoSQL Injection par bhi laagu hota hai. Agar ghair-muatabar user input ko seedha query mein shamil kar diya jaye, to hamare paas khud query ko modify karne ka mauqa hota hai. Taham, NoSQL Injection ke saath, agar hum mojooda query se bahar na bhi nikal sakein, tab bhi hamare paas query ko manipulate karne ka mauqa hota hai. Is liye, NoSQL Injection ki do mukhya aqsam hain:

* **Syntax Injection:** Yeh SQL injection jaisa hai, jahan hamare paas query se bahar nikalne aur apna payload inject karne ki salahiyat hoti hai. SQL injection se is ka bunyadi farq woh syntax hai jo injection attack karne ke liye istemal hota hai.
* **Operator Injection:** Agar hum query se bahar na bhi nikal sakein, to hum mumkina taur par aik NoSQL query operator inject kar sakte hain jo query ke behavior ko manipulate karta hai, jis se hamein authentication bypasses jaise attacks karne ka mauqa milta hai.

Is room mein, hamara mukhya focus Operator Injection aur un mukhtalif tareeqon par hoga jin se is ka faida uthaya ja sakta hai. Is ki wajah yeh hai ke Syntax Injection ke cases itne aam nahi hain, kyunki queries banane ke liye istemal hone wali zyada tar libraries aise filters laagu karti hain jo aapko syntax mein inject karne se rokti hain. Taham, kyunki user input mukhtalif ho sakta hai, yahi filters aksar Operator Injection ke liye vulnerable ho sakte hain. Albatta, hum room ke aakhir mein aik Syntax Injection ki misal bhi cover karenge.

**NoSQL Mein Kaise Inject Karein**

Jab hum dekhte hain ke NoSQL filters kaise banaye jate hain, to kisi bhi payload ko inject karne ke liye unhein bypass karna na-mumkin lag sakta hai, kyunki woh aik structured array banane par munhasir hotay hain. SQL injection ke bar-aks, jahan queries aam taur par saada string concatenation se banti thin, NoSQL queries ko nested associative arrays ki zaroorat hoti hai. Attacker ke nuqta-e-nazar se, is ka matlab yeh hai ke NoSQL inject karne ke liye, kisi ko application mein arrays inject karne ke qabil hona chahiye.

Khushqismati se hamare liye, bohot si server-side programming languages HTTP Request ki query string par aik khaas syntax istemal kar ke array variables pass karne ki ijazat deti hain. Is misal ke maqsad ke liye, aaiye aik saada login page ke liye PHP mein likhe gaye neeche diye gaye code par focus karein:

```php
<?php
$con = new MongoDB\Driver\Manager("mongodb://localhost:27017");
if(isset($_POST) && isset($_POST['user']) && isset($_POST['pass'])){
        $user = $_POST['user'];
        $pass = $_POST['pass'];

        $q = new MongoDB\Driver\Query(['username'=>$user, 'password'=>$pass]);
        $record = $con->executeQuery('myapp.login', $q );
        $record = iterator_to_array($record);

        if(sizeof($record)>0){
                $usr = $record[0];

                session_start();
                $_SESSION['loggedin'] = true;
                $_SESSION['uid'] = $usr->username;

                header('Location: /sekr3tPl4ce.php');
                die();
        }
}
header('Location: /?err=1');
?>

```

Web application MongoDB ko query kar rahi hai, `"myapp"` database aur `"login"` collection istemal karte hue, aur koi bhi aisa document maang rahi hai jo `['username'=>$user, 'password'=>$pass]` filter pass kare, jahan `$user` aur `$pass` dono seedha HTTP POST parameters se hasil kiye gaye hain. Aaiye dekhte hain ke authentication bypass karne ke liye hum Operator Injection ka faida kaise utha sakte hain.

Agar kisi tarah hum `$user` aur `$pass` variables ko neeche diye gaye content ke saath aik array bhej sakein:

```php
$user = ['$ne'=>'xxxx']
$pass = ['$ne'=>'yyyy']

```

To banne wala filter aakhir mein kuch aisa dikhega:

```php
['username'=>['$ne'=>'xxxx'], 'password'=>['$ne'=>'yyyy']]

```

Hum database ko dhoka de kar koi bhi aisa document wapas mangwa sakte hain jahan username `'xxxx'` ke barabar na ho, aur password `'yyyy'` ke barabar na ho. Is se shayad login collection ke tamam documents wapas aa jayein. Nateeje ke taur par, application samjhegi ke sahi login ho gaya hai aur hamein database se hasil hone wale pehle document ke mutabiq user ke privileges ke saath application ke andar le jayegi.

Jo masla abhi tak hal nahi hua woh yeh hai ke POST HTTP Request ke hissay ke taur par array kaise pass kiya jaye. Maloom yeh hota hai ke PHP aur bohot si doosri languages POST Request Body par neeche di gayi notation istemal kar ke array pass karne ki ijazat deti hain:

```text
user[$ne]=xxxx&pass[$ne]=yyyy

```

To aaiye apna pasandeeda proxy chalayein aur isay test karne ki koshish karein. Is guide ke liye hum Burp Proxy istemal karenge.

---

# Q

yeh arrays kya hoty hain or nested associative arrays ka kya matlab

# A

### Array Kya Hota Hai?

Simple lafzon mein **array** aik aisa dabba (container) hai jis mein aik hi naam ke andar multiple values store ki ja sakti hain.

* **Indexed array (numbered list):** Values ko index (`0, 1, 2...`) se pehchana jata hai.
```php
$fruits = ['apple', 'mango', 'banana'];
// $fruits[0] => 'apple'

```



### Associative Array Kya Hota Hai?

**Associative array** mein numbers ke bajaye **key => value** pairs hotay hain. Har value ka aik naam (key) hota hai, bilkul JSON object ya Python dictionary ki tarah.

```php
$userFilter = [
    'username' => 'habib',
    'role'     => 'admin'
];

```

Yahan `'username'` key hai aur `'habib'` uski value hai.

### Nested Associative Array Ka Kya Matlab?

**Nested** ka matlab hai "aik ke andar doosra". Jab kisi associative array ki **value** khud aik aur associative array ho, to woh **nested associative array** ban jata hai.

```php
$queryFilter = [
    'username' => [
        '$ne' => 'xxxx'
    ]
];

```

Yahan:

1. Bahar wala array batata hai ke kis field ko check karna hai (`'username'`).
2. Andar wala (nested) array batata hai ke **kaise** check karna hai (`'$ne' => 'xxxx'`, matlab `'xxxx'` ke barabar na ho).

### Pentesting Mein Iska Asar Kya Hai?

Normal login mein developer expect karta hai ke `$_POST['user']` aik **string** hoga (`'habib'`). Agar PHP usko check kiye baghair `MongoDB\Driver\Query` mein daal de, aur attacker `user[$ne]=xxxx` bhej de, to PHP usko string ke bajaye nested associative array bana deta hai:

```text
POST body: user[$ne]=xxxx&pass[$ne]=yyyy
                │
                ▼ PHP parsing
$_POST['user'] = ['$ne' => 'xxxx']
$_POST['pass'] = ['$ne' => 'yyyy']
                │
                ▼ MongoDB query filter
['username' => ['$ne' => 'xxxx'], 'password' => ['$ne' => 'yyyy']]

```

SQL injection mein hum **quote** (`'`) laga kar string todte thay; NoSQL operator injection mein hum **bracket notation** (`[$ne]`) laga kar type/structure badal dete hain.

---

# Q

PHP web server main hota hai ya phir backend main

# A

**PHP dono jagah ka hissa samjha jata hai—lekin asal mein yeh backend language/runtime hai jo web server ke saath mil kar kaam karta hai.**

### Dono Ka Asal Farq

* **Web Server (jaise Apache ya Nginx):** Iska kaam HTTP request receive karna, static files (HTML, CSS, images) bhejna, aur dynamic requests ko forward karna hai.
* **Backend / Application Layer (jaise PHP):** Iska kaam business logic chalana, sessions/auth check karna, database se query karna, aur final response banana hai.

### Tumhare XAMPP Setup Mein Kaise Chalta Hai

Jab tum apne PC par XAMPP chalate ho to yeh alag-alag roles hotay hain:

1. **Browser** `POST /login.php` bhejta hai.
2. **Apache (Web Server)** request pakarta hai aur dekhta hai ke file `.php` hai.
3. **PHP (Backend Runtime / PHP-FPM ya mod_php)** code execute karta hai, MongoDB/MariaDB se baat karta hai, aur HTML/redirect banata hai.
4. **Apache** woh output wapas browser ko bhej deta hai.

### Pentester Angle (Kyun Zaroori Hai?)

* **Web Server level bugs:** Misconfigured headers, wrong virtual host routing, exposed `/server-status`.
* **Backend / PHP level bugs:** `$_POST['user']` ka type check na hona (NoSQL operator injection), SQLi, LFI/RFI, broken auth.

Kabhi-kabhi log "PHP web server" isliye keh dete hain kyunki `php -S` jaisa built-in dev server bhi hota hai, lekin production mein **web server + PHP backend** alag roles nibhate hain.
