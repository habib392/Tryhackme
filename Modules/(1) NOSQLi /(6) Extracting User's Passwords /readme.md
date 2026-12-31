**Users Ke Passwords Nikalna**

Is waqt tak hamare paas application ke tamam accounts ki access aa chuki hai. Taham, asal mein istemal hone wale passwords nikalne ki koshish karna zaroori hai kyunki woh doosri services mein bhi reuse ho sakte hain. Is maqsad ke liye, hum `$regex` operator ka ghalat istemal (abuse) karenge taake server se aise sawalon ka silsila poochha ja sake jo hamein passwords wapas hasil karne dein—aik aise amal ke zariye jo hangman game khelne jaisa lagta hai.

Sab se pehle, pehle se daryaft kiye gaye users mein se aik ko lete hain aur uske password ki length ka andaza lagane ki koshish karte hain. Is ke liye hum neeche diya gaya payload istemal karenge:

Ghaur karein ke hum database se poochh rahe hain ke kya koi aisa user hai jis ka username `admin` ho aur password regex `^.{7}$` se match karta ho. Yeh bunyadi taur par 7 length ka aik wildcard lafz zahir karta hai. Kyunki server login error ke saath jawab deta hai, hamein pata chal jata hai ke user `admin` ke password ki length 7 nahi hai. Kuch trial aur error ke baad, hum aakhirkar sahi jawab tak pohnch gaye:

Ab hamein maloom hai ke user `admin` ke password ki length 5 hai. Ab asal content maloom karne ke liye, hum apne payload ko is tarah tabdeel karte hain:

Ab hum 5 length ke regex (aik letter `c` aur 4 dots) ke saath kaam kar rahe hain, jo daryaft shuda password length se match karta hai, aur poochh rahe hain ke kya `admin` ka password `^c....$` regex se match karta hai, jis ka matlab hai ke yeh lowercase `c` se shuru hota hai, jis ke baad koi bhi 4 characters hain. Kyunki server ka response invalid login hai, ab hamein pata hai ke password ka pehla letter `"c"` nahi ho sakta. Hum tamam mojooda characters par iterate karte rehte hain jab tak hamein server se kamyab response na mil jaye:

Is se tasdeeq ho jati hai ke `admin` ke password ka pehla letter `'a'` hai. Yahi amal baaki letters ke liye bhi dohraya ja sakta hai jab tak poora password recover na ho jaye. Zaroorat parne par isay doosre users ke liye bhi dohraya ja sakta hai.

### Screenshots Ka Quick Check

* `^.{7}$` → `Location: /?err=1` (length 7 nahi)


* `^.{5}$` → `Location: /sek...` redirect (length 5 confirm)


* `^c....$` → `Location: /?err=1` (pehla letter `c` nahi)


* `^a....$` → `Location: /sekr3t...` redirect (pehla letter `a` confirm)


*(Note: Real testing mein `^` aur `$` ke ilawa agar password mein regex special characters hon, ya Burp Intruder/script se character-by-character automation chalai jaye, to kaam bohot tez ho jata hai.)*

# Q

phir agar 2nd ya 3rd character find krna hoo too phir payload kya hoga 

# A

Jab password ki length (farz karo `5`) confirm ho jaye, to har position ke liye dots (`.`) shift karte jaate hain.

### 2nd Character Find Karne Ke Liye

Agar 1st character `a` mil chuka hai, to 2nd position par guess lagao aur baaki slots mein `.` rakho:

```text
user=admin&pass[$regex]=^aX...$&remember=on

```

* Yahan `X` ki jagah test character aayega (for example `^ab...$`, `^ac...$`).

### 3rd Character Find Karne Ke Liye

Jab 1st aur 2nd dono mil jayein (farz karo `ab`), to 3rd position ke liye:

```text
user=admin&pass[$regex]=^abX..$&remember=on

```

* `^` start aur `$` end lock rakhte hain, isliye total characters hamesha `5` hi rehte hain.

### Short-Circuit / Faster Alternative (Quantifiers)

Har baar exact dots count karne ke bajaye prefix matching bhi kaam karti hai:

* 2nd letter check: `^aX`
* 3rd letter check: `^abX`
* *Catch:* Agar password mein regex meta-characters hon (`.`, `*`, `+`, `?`, `[`, `]`, `^`, `$`), ya MongoDB case-insensitivity/options enable hon, to false positives aa sakte hain; isliye final verify hamesha `^...$` se kar lena.
