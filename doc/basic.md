# Phonology

### Main series
|               | Labial | Dental           | Velar       |
| ------------- | ------ | ---------------- | ----------- |
| **Plosive**   | p, b   | t, d             | k \<c>, g   |
| **Nasal**     | m      | n                | ŋ \<n>*     |
| **Fricative** | f, v   | θ \<th>, ð \<dh> | x ~ χ \<ch> |
\* Only before /g/.

### Other
- /r/, /ɾ/ \<r> (Complementary distribution)
- /l/
- /h/ (Complementary with /x/)
- /y/
- /s/
### Vowels

Vowels come in pairs which are roughly tense/lax.  These are called weak and strong.

| Weak   | Strong |
| ------ | ------ |
| æ \<a> | ɑ \<á> |
| ɛ \<e> | e \<é> |
| ɪ \<i> | i \<í> |
| ɔ \<o> | o \<ó> |
| y \<u> | u \<ú> |
/ɑi/ and /ɑu/ are realized as diphthongs.
# Phonotactics
In general, phonotactics works at the syllable level with some exceptions. The following EBNF describes the underlying form of the syllable, which is then realized through several phonological processes.

Syllable ::= \<Onset> Vowel \<Coda>

Onset ::= UnvoicedStop |  Sonorant
where by Sonorant I mean Fricative, Nasals and all Other (not including /ŋ/, which only occurs in PrenasalizedStop)

Coda ::= UnvoiceStop | Sonorant | PrenasalizedStop

PrenasalizedStop := /mb/ | /nd/ | /ŋg/

Words may not end in stops, but see below about prenasalized stops. Nether may they occur intervocalically; see the discussion of lenition below.  /h/ is the allophone of /x/ that occurs intervocalically or at the beginning or a word.  Similarly,  /ɾ/ occurs as in intervocalic allophone of /r/.

Words may not end in stops.  However, they are allowed to end in *latent* stops, after a nasal.  This is a prenasalized stop that is realized as a compensatorily lengthened nasal, while the stop is not pronounced.  This, a theoretical word "amb" would be realized as a "amm".  Any suffixes or compounding at the end of the word will allow the /b/ to be prounounced: thus this word has a nominative "amba".  Note that that /ŋ/ is not allowed except in prenasalization, so "ng" /ŋg/ is lengthened to "nn" /n:/.

Stops are not allowed intervocallically.  However, if a word begins with a stop and prefix or compound element is added to it to make the stop intervocalic, it is weakened through lenition.

| **Unweakened ** | **Weakened** |
| --------------- | ------------ |
| p               | f            |
| t               | th           |
| c               | h            |
For example, "cir", "ship", does not become \*"técir", "to the ship", but instead "téhir."

Weak vowels must be followed by a consonant (in the same word).  Strong vowels can also be followed by a vowel or word boundary.
