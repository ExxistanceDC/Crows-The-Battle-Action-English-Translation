 <div align="center"><img src="https://github.com/user-attachments/assets/a2252318-d752-4838-b6e3-b54a1b6662ca" /></div>

# Crows English Translation

An English translation patch for the Sega Saturn Japanese-exclusive side-scrolling beat 'em up, <a href="https://segaretro.org/Crows:_The_Battle_Action_for_SegaSaturn">Crows: The Battle Action</a>.

The game itself is based on the manga, <a href="https://en.wikipedia.org/wiki/Crows_(manga)">Crows</a>.

## Table of Contents
1. [Overview](#Overview)
1. [Screenshots](#Screenshots)
1. [About the Game](#About-the-Game)
1. [Patching Instructions](#Patching-Instructions)
1. [Helpful Game Tips](#Helpful-Game-Tips)
1. [Credits & Special Thanks](#Credits)
1. [Release Changelog](#Release-Changelog)



## **Overview**

Crows is a rather charming little beat 'em up with a fun SD ("Super Deformed") style. The game is extremely playable in its original Japanese, with many existing English elements. But in typical **An Exxistance Joint<sup>TM</sup>** fashion, I wanted to get those last remaining elements translated to English so that the game would be fully localized. 

With that goal in mind, the following changes have been implemented:

- Translated opening narrative
- New English title screen logo
- Updated logo on Options/Character Select scrolling background screen
- Translated and redrawn character names on Character Select screen
- Translated and redrawn "Combination Builder" screen, including all move names
- Subtitles added to Japanese-only ending audio 
- _Extremely_ minor grammatical errors fixed:
   - End credits: incorrect singular title changed to plural
   - Small billboard graphic changed from "Now on Sell" to "Now on Sale"
   - "Combination builder" header -> "Combination **B**uilder"

It's worth noting that the original Crows manga will be <a href="https://www.behindthemanga.com/post/kodama-tales-picks-up-manga-series-crows-for-february-2027-release">released in English</a> in February 2027. And while this is a completely unrelated, _unofficial_ effort, it's worth checking out if you're interested!

## **Screenshots**

<!-- Row 1 -->
<p>
   <img width="500" alt="GM_fix" src="https://github.com/user-attachments/assets/f2e94ad0-ce31-453e-8cc2-002f59f3dc2d" />
   <img width="500" alt="Battle" src="https://github.com/user-attachments/assets/90ac3ba0-1e6a-442c-b33a-30f8461787eb" />
</p>

<!-- Row 2 -->
<p>
  <img width="500" alt="Title_screen"  src="https://github.com/user-attachments/assets/ee20f339-1285-469a-a67d-0b85a96e7fa3" />

  <img width="500" alt="Options" src="https://github.com/user-attachments/assets/5eb680f0-293a-4776-ab09-3478e0f445d5" />
</p>

<!-- Row 3 -->
<p>
  <img width="500" alt="Character_Select" src="https://github.com/user-attachments/assets/75e10988-3e5a-4c38-a738-644ca16dc58b"/>
  <img width="500" alt="Combo_Builder" src="https://github.com/user-attachments/assets/8c908827-0a10-4234-a518-e891fe3036ee" />
</p>

<!-- Row 4 -->
<p>
  <img width="500" alt="Endings_subs" src="https://github.com/user-attachments/assets/93a3c862-c141-4ccd-83c3-35efebb99b98" />
  <img width="500" alt="Opening_crawl" src="https://github.com/user-attachments/assets/7ced82d2-d6fe-4a2a-b4db-86acbbe0bb97" />
</p>


## **About the Game**

<div align="center">
<table>
  <tr>
    <td><strong>Original Title</strong></td>
    <td>クローズ　～ＴＨＥ　ＢＡＴＴＬＥ　ＡＣＴＩＯＮ　ＦＯＲ　ＳＥＧＡＳＡＴＵＲＮ～</td>
  </tr>
  <tr>
    <td><strong>Localized Title</strong></td>
    <td>Crows</td>
  </tr>
  <tr>
    <td><strong>Developer</strong></td>
    <td>ATHENA</td>
  </tr>
  <tr>
    <td><strong>Publisher</strong></td>
    <td>ATHENA</td>
  </tr>
    <tr>
    <td><strong>Original Release Date</strong></td>
    <td>1997-12-18</td>
  </tr>
 </table>
</div>


## **Patching Instructions**

The patch is shipped as an XDelta patch. 

### XDelta Instructions ###

1. Grab an XDelta patching utility like <a href='https://www.romhacking.net/utilities/704/'>Delta Patcher</a>
2. Unzip patch bundle
3. Open **'DeltaPatcher.exe'**
4. For the Original File, locate Track 01 of the original Crows disc (for example: <kbd>Crows - The Battle Action for SegaSaturn (Japan) (Track 01).bin</kbd> )
5. Locate the <kbd>Crows_English_Translation_v1.0.xdelta</kbd> patch.
6. Click **'Apply Patch'**
7. If successful, Track 01 will be replaced with the patched track.

**--> Important! <--**
- Tested with release <kbd>Crows - The Battle Action for SegaSaturn (Japan)</kbd>
- Tested in Ymir, Kronos, and Mednafen emulators, and on real hardware with Satiator.

## Helpful Game Tips ##

- You can get grant yourself additional credits by pressing **Start** on the Title screen, and then pressing **L + R** together. Do this four times and you can increase your maximum credits to nine.



## **Credits**

**Translation**
- Duralumin
- Exxistance

**Texture Art**
- Exxistance

**QA**
- Exxistance

**Special Thanks**
- Duralumin (for always being willing to jump in and lend their time)

## **Release Changelog**

- **Version 1.0 (12/29/2026)**
  - Initial release


