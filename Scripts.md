# Overview

For a long time (65KYA to 45KYA) the Medalian language didn't have a systematic writing script - in fact, at that time there is not a single "**Medalian**" language. Different factions, tribes, and nations speak their different local dialects, and despite the very early effort of unification, cultural changes exist and a single "Medalian" identity wasn't formed until the determining battle at *Hanfgul* where the *Nanli* tribe finally lost to the Nation of *Gonggi*, and **the total war** <!--Too many "total wars", we need a better name, e.g. "war of Cultures" or "The War of (A Location)"; Also we might want to adjust those tribe names slightly when the Medalian root vocabulary table is done.--> ended with all 36 western nations surrender to the east, and the new world recognized **Abahutan** as its leader <!--Abahutan can still exist as pre-Medalian time name, but per Medalian time, the word should not be more than 3YY because it sounds too verbose. Also, I thought the leader in this was Konralika because Ora Busa Lika was from there?-->. Ever since, the Abahutania have been trying to standardize trading, measuring, transportation of goods, and global communication. In the year of 42375 AME, the great Abahutania king invented a system of writing known as "Saris Ohi" <!--Saris: Writing, Ohi: Script-->, initially used for documenting financial records for the imperial court. Later in year 42300 AME, the Konralika Court - Imperial Court of Nations - formed, and the headmaster of the court **Falin Bansai Amuken** announced the **Edict of the World** (天下诏书), populating a new consistent form of writing for all populations across Kai under the Konralika regime.

(I still need a distinct name for the invented new "Medalian language" to differentiate it from the collective term "Medalian language(s)" - not just its script system)

Some 20K years later, when the first Queen of Medala **Ora Busa Lika** started in the town of **Pouma**, she initiated and her followers used a new modified form of writing that simplified earlier Konralika Court scripts <!--Konralika or Abahutania course?-->. That's the foundation of modern Medalian Scripts we have now. The new script system is called **Xilika**.

There are a few variations of Medalian scripts, or different fonts, that can be used on different medium and by using somewhat different writing formats - notable example being **the circular writing style used for decorative elements**, and a more unrestrained writing style that looks like **wild scribbles**.

Scripts of Medalian:

1. Major Types: Xilika (), ???, (Phenom Alphabet) <!--It's necessary for Medalians to have their own Phenom alphabet, which is almost 1-1 mapping to our own [[Alphabet and Phonetic Table]], but in their own alphabet symbols, like how Taiwan represent Chinese sounds with [Tong Yong Pin Yin](https://en.wikipedia.org/wiki/Tongyong_Pinyin)-->
2. Typography Types: (the circular writing style used for decorative elements), (wild scribbles), (Chinese/Korean letter like word-making system; Notice per Root table, all those glyphs are originally sound-based: whatever component-wise connections are established during glyph creation time)
3. Romanization/Localized Transliteration: English Alphabet

## Xilika (西里卡文)

Every written sentence in Medalian represents a (slightly curved) **forward path**. Meaning along the path is notated by using **changes**.

The (current implementation of) Medalian script contains two parts: the "changes" representing vowels, and the "marks" representing consonants. Some forms of punctuations are deployed as well, notably spaces, crosses, and straight bars - though those are not strictly necessary.

## Uensuri (苏里文)

There is, however, a shorthand for otherwise mouthful writing in Xilika called Uensuri - multiple different syllables can map to different glyphs for quicker short-hand writing of many words. This is widely used in a variety of both formal and casual circumstances.

# Features

## Bilaterals

To solve the problem of writing multiple consonants together, Medalian script uses a special "consonant + vowel" combination as bilateral in such scenarios. (Notice this might not be necessary if we instead of use hadash to denote constants, we use hadash to denote vowels instead).

# Elements

* Instead of denoting consonants with hadash, which are too many, we should instead indicate vowels with hadash.
* We can always demand, and thus constraint pronunciation this way, that all syllables are a "single constant + a single vowel", and the writing order is indeed from left to right, however, vowels are denoted to the left to the consonants, either above or below "the path". For instance, Medala is written  thus as M-D-L as solid parts of the parts, and e-a-a denoted to the left of those consonants, this way preserving a similar structure to original vowel-first structure (this is also similar to Hebrew having vowels either above or below a consonant). Now to solve the issue with vowel-endings sound like Japanese, we allow vowels to directly incorporate consonant sounds, like in Chinese, or simply allow an additional consonants to be written without a vowel.