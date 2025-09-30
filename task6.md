# Task 6 – Create and Evaluate Strong Passwords

## Objective  
The objective of this task was to practically test different types of passwords, evaluate their strength using online tools, and understand the role of length and complexity in securing user accounts.  

---

## Tools Used  
- **Password Strength Checker:** [passwordmeter.com](https://passwordmeter.com)  
- **Have I Been Pwned (HIBP):** To check if a password has been leaked before  
- **Crack Time Estimation:** Based on password length and character set  

---

## Practical Steps  

1. **Created Test Passwords**  
   - Designed four passwords with increasing levels of complexity.  
   - Included weak, medium, strong, and very strong examples.  

2. **Strength Testing**  
   - Entered each password into the password strength checker.  
   - Collected strength scores and tool feedback.  

3. **Breach Check**  
   - Tested common passwords like `password123` against the HIBP database.  
   - Confirmed that weak ones are already leaked in millions of breaches.  

4. **Crack Time Approximation**  
   - Estimated brute-force crack time based on length and variety of characters.  

---

## Results  

| Password Example   | Length | Score (Meter) | HIBP Result | Estimated Crack Time | Observations |
|--------------------|--------|---------------|-------------|----------------------|--------------|
| `password123`      | 11     | Weak (22%)    | Found in breaches | < 1 second | Common, predictable |
| `P@ssw0rd2024`     | 12     | Medium (56%)  | Found in breaches | Minutes to hours | Still dictionary-based |
| `T!mE2$Fly#2025`   | 14     | Strong (88%)  | Not found | Months–years | Passphrase style, balanced |
| `9dL#xQ2!pW8$kT`   | 14     | Very Strong (100%) | Not found | Centuries+ | Random, highly secure |

---

## Key Learnings (Practical Insights)  

- **Weak vs. Strong**: Creative spellings like `P@ssw0rd` are still weak if dictionary-based.  
- **Length > Complexity**: A 16-character passphrase is stronger than an 8-character random string.  
- **Breach Awareness**: Even “complex” passwords are unsafe if leaked. Always check against breach databases.  
- **Usability**: Random strings are secure but hard to remember. Passphrases offer a better balance.  
- **Defensive Layers**: Multi-Factor Authentication (MFA) blocks attackers even if a password is stolen.  
- **Password Managers**: Essential for creating and storing strong unique passwords.  

---

## Common Attacks  

- **Brute Force**: Tries all combinations. Long, random passwords make this impractical.  
- **Dictionary Attack**: Uses common wordlists. Avoid dictionary words to stay safe.  
- **Credential Stuffing**: Uses leaked credentials on other sites → avoid reusing passwords.  
- **Phishing**: Tricks users into revealing passwords. Mitigate with MFA + awareness.  

---

## Conclusion  

Weak passwords (`password123`) are crackable in seconds and often appear in breach databases. Stronger ones, especially **long passphrases** or **random strings**, resist brute force and dictionary attacks, with estimated crack times reaching centuries.  

**Best practice:**  
- Use **long, random, unique** passwords  
- Prefer **memorable passphrases** for daily accounts  
- Always enable **MFA**  
- Rely on **password managers** for security and convenience  

This hands-on evaluation proves that password strength is not just theory—it directly impacts how resistant an account is to real-world attacks.  
