# Flag on the flag 
**Category:** OSINT  
**Difficulty:** Easy   
**Author:** LosFuzzys  
**Flag:** `LosFuzzys{y0lO!}`

## Challenge Description

> We have been traveling to quite a few on-site CTFs in the past few years. To be sure that we get at least one flag, we always make sure to bring our own one. It's our lucky charm and now we want to share it with you!

The challenge description hinted that the team had a physical flag that they carried to onsite CTF competitions. Our goal was to find that flag and investigate the hidden information on it.

## Investigation

### Step 1: Finding the Team Flag

I started by searching for LosFuzzys and looking through their online presence, particularly their team photos and CTF-related materials.

I eventually found pictures of the LosFuzzys team holding their purple team flag.

The flag contained the following text:

- `LosFuzzys`
- `DON'T FEED THE BUGS`
- `HTTPS://HACK.MORE.SYSTEMS`

More importantly, there was a strange hexadecimal string printed along the bottom edge of the flag.

### Step 2: Extracting the Hexadecimal String

After examining a higher-resolution image, I extracted the following hexadecimal value:

```text
0E2D31043738383B31393B722E0D633F
```

Since it was hexadecimal data, I suspected that it might be encrypted or encoded.

### Step 3: Identifying the XOR Encryption

The challenge provided the expected flag format:

```text
LosFuzzys{.*}
```

This gave me a known plaintext prefix: `LosFuzzys{`.

Comparing the hexadecimal bytes with the expected prefix revealed a repeating XOR key of:

```text
0x42
```

### Step 4: Decrypting the Hexadecimal Data

I used Python to convert the hexadecimal string into bytes and XOR each byte with `0x42`.

**Python script:**

```python
cipher = bytes.fromhex(
    "0E2D31043738383B31393B722E0D633F"
)

plaintext = bytes(b ^ 0x42 for b in cipher)

print(plaintext.decode())
```

**Output:**

```text
LosFuzzys{y0lO!}
```

## Final Flag

```text
LosFuzzys{y0lO!}
```

## Conclusion

This challenge was a fun combination of OSINT and basic cryptography. The main task was finding the LosFuzzys team flag in their photographs and recognizing the hexadecimal data printed on it.

Using the expected flag format as known plaintext, I identified the XOR key (`0x42`) and successfully recovered the flag.

**Lesson learned:** Sometimes the flag isn't hidden in a file or a website. It might be printed right on a team's lucky charm!
