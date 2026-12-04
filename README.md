# Lab 5: TryHackMe Vulnerable Machine

**Room:** Overheard at Breakfast (OSINT)

---

## 1. Target & Scope
- **Target Handle / Name:** `Lambo!` (`@Lambo` / `Lam-boh`)
- **Associated Location:** Byte Lotus Hotel / Resort
- **Discovered Email:** `lambobytelotushotel@gmail.com`
- **Platform Clue:** Free profile/link-in-bio service starting with **G** (**Gravatar**), despite claims that everything was wiped.
- **Objective:** Analyze the intercepted conversation, pivot from discovered identifiers to the target's Gravatar profile using email hashes, decode any hidden/encoded bio data, and recover the flag.

<img width="803" height="853" alt="Screenshot 2026-11-21 144337" src="https://github.com/user-attachments/assets/20a5993d-3d83-4fe8-98ad-05345662b6bf" />

---

## 2. Methodology Used
- **Conversation & Clue Extraction (SOCMINT):** Reviewed the chat transcript to extract target aliases, workplace/location references, contact email addresses, and platform hints.
- **Cryptographic Hash Pivoting (OSINT):** Generated MD5 and SHA-256 hashes of the target email address (`lambobytelotushotel@gmail.com`) to locate or query the associated Gravatar profile/avatar endpoint.
- **Data Encoding & Decoding:** Inspected the Gravatar profile bio for encoded text (such as Base64) and decoded it to recover the readable flag.

---

## 3.0 Step-by-Step Walkthrough

### 3.1 Download the Task File in Room Access and Analyze the Conversation

- **Procedure:** Downloaded the task material from the TryHackMe room and read through the conversation between **Ponzi - Influencer** and **Lambo!** to gather initial OSINT leads.
   
   Read through the chat between **Ponzi - Influencer** and **Lambo!** to capture `Byte Lotus`, `lambobytelotushotel@gmail.com`, and the hint regarding a tool starting with `G`.

   <img width="943" height="640" alt="Screenshot 2026-11-21 144414" src="https://github.com/user-attachments/assets/212c7689-edc3-4d57-8cd0-0592ca488c57" />

   - **Findings & Significance:** Extracted key identifiers from the transcript, including the **Byte Lotus** hotel/resort reference, the email address **`lambobytelotushotel@gmail.com`**, and context around Lambo's online footprint. These details anchor subsequent OSINT lookups.

---

   
### 3.2 Recognize the Clue in the Conversation by Lambo

- **Procedure:** Focused on Lambo's statements in the chat log to identify platform hints or claims about deleted/wiped profiles.

<img width="942" height="147" alt="image" src="https://github.com/user-attachments/assets/e618b2ce-4484-4c6a-82ce-deed6029a1d3" />


 - **Findings & Significance:** Identified the clue pointing to a service starting with **G** (**Gravatar**) alongside claims that everything was wiped. In OSINT   investigations, claims that data was "wiped" often leave residual public profiles, avatars, or bios behind.

---


### 3.3 Generate Email Hashes & Locate Gravatar Profile:

- **Procedure:** Computed the MD5 and SHA-256 hashes of `lambobytelotushotel@gmail.com` (using `echo -n` so a trailing newline does not alter the hash) and used the resulting hash/lookup to locate Lambo's Gravatar profile.

- **echo -n "lambobytelotushotel@gmail.com" | md5sum**

- **echo -n "lambobytelotushotel@gmail.com" | sha256sum**
   

   <img width="1912" height="847" alt="image" src="https://github.com/user-attachments/assets/ff50998b-a661-44fc-8f8a-52343dfe4e7b" />
   

   <img width="1882" height="738" alt="Screenshot 2026-11-21 152410" src="https://github.com/user-attachments/assets/24e84020-0457-42bc-b21c-436a0a65eff2" />
   

  - **Findings & Significance:** Generated the MD5 and SHA-256 digests and successfully located the Gravatar profile associated with lambobytelotushotel@gmail.com. Because Gravatar maps email hashes to user profiles and metadata, hashing the email bridges a private/contact identifier to a public profile.


---
   
### 3.4 Decode the Base64 string You Found In The Profile Bio:

- **Procedure:** Inspected the discovered Gravatar profile bio, and decoded it using base64 -d.
   
  Command Executed: `echo "<base64_string>" | base64 -d`

   <img width="767" height="195" alt="Screenshot 2026-11-21 153220" src="https://github.com/user-attachments/assets/834bf3f2-6d82-44bb-b34d-5b6d1c13c487" />

    - **Findings & Significance:** Decoding the Base64 string revealed the hidden plaintext message/flag. Authors frequently encode flags or clues in Base64 inside profile bios so they are not immediately obvious at a glance.

---

### 3.5 Copy the Decoded Flag, Paste It Into TryHackMe, And Submit:

- **Procedure:** Copied the decoded flag value from the terminal and submitted it into the TryHackMe room answer field.
   
   <img width="1070" height="148" alt="Screenshot 2026-11-21 154344" src="https://github.com/user-attachments/assets/9e6c6f13-c25d-4276-adef-213506a787d0" />

    - **Findings & Significance:** TryHackMe accepted the flag, validating the full OSINT chain from chat transcript analysis to email hash pivoting and Base64 decoding.
    - **Note that the flag was submitted and accepted in TryHackMe.**
