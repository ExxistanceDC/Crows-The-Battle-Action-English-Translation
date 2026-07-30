 <div align="center"><img width="600" alt="Astra_Splash_Cover"  /></div>

# CROWS English Translation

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

Crows: The Battle Action (friends, I'm just gonna call it CROWS from here on out) is a rather charming little beat 'em up a fun SD ("Super Deformed") style to it. The game is extremely playable in its original Japanese, with many existing English elements. But in typical **An Exxistance Joint** fashion, I wanted to get those last remaining elements translated to English so that the game would be fully localized. 

To that end, the following changes have been implemented:

- Full game dialogue translation alongside implementation of single byte encoding with new 8 x 16 monospaced font
- Translated UI elements
- Modified name entry scream to support English alphabet
- Localized title screen (removal of Japanese text)
- Removal of JP subs in the intro video
- Translated save warning screens



## **Screenshots**

<!-- Row 1 -->
<p>
  <img width="500" alt="Choose_Professional" src="https://github.com/user-attachments/assets/a9b90e04-88f5-4aea-8b7d-22233bbed9fe" />
  <img width="500" alt="Options" src="https://github.com/user-attachments/assets/264b8373-07ea-443f-b96e-50940e9ae651" />
</p>

<!-- Row 2 -->
<p>
  <img width="500" alt="Choose_Professional" src="https://github.com/user-attachments/assets/1d7b32d9-c80d-4b94-bc78-8f9f3ece2e65" />
  <img width="500" alt="Gameplay_screenshot" src="https://github.com/user-attachments/assets/2ab17fe0-1d9f-4c31-aedd-f5e80cca1e8d" />    
</p>

<!-- Row 3 -->
<p>
  <img width="500" alt="Options" src="https://github.com/user-attachments/assets/c09c36dd-bc4f-42ea-bd08-df76f5ae6e9c" />
  <img width="500" alt="Options" src="https://github.com/user-attachments/assets/11b8c1f2-5e0a-44cc-b73c-cf0f13a4ca13" />
</p>

<!-- Row 4 -->
<p>
  <img width="500" alt="Choose_Professional" src="https://github.com/user-attachments/assets/2a344806-8b94-4c5d-b522-e24449898ae2" />
  <img width="500" alt="Title Screen" src="https://github.com/user-attachments/assets/1a36b523-fa46-4b9d-8038-28ddc5b107d4" />    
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
    <td>CROWS</td>
  </tr>
  <tr>
    <td><strong>Developer</strong></td>
    <td>Betop</td>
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
4. For the Original File, locate Track 01 of the original Cyber Doll disc (for example: <kbd>Cyber Doll (Japan) (Track 01).bin</kbd> )
5. Locate the <kbd>Cyber_Doll_English_Translation_v1.0.xdelta</kbd> patch.
6. Click **'Apply Patch'**
7. If successful, Track 01 will be replaced with the patched track.

**--> Important! <--**
- Tested with release <kbd>Cyber Doll (Japan)</kbd>
- Test in Ymir, Kronos, and Mednafen emulators, and on real hardware with Satiator.

## Helpful Game Tips ##

- The game has a robust debug mode where you can play with the battle mode, listen to music tracks, view all story strings, and more. Access it by holding **X + Y + Z** and pressing **Start** during the I'MAX logo.



## **Credits**

**Translation**
- Duralumin
- Exxistance

**Texture Art**
- Exxistance

**QA**
- Exxistance

**Special Thanks**
- <a href='https://32bits.substack.com/'>Bo Bayles</a> (whose cracking of the game's custom text encoding really unlocked this translation)
- Malenko (who also posted some helpful insight/clues about this game)
- Majuular (whose great video <a href="https://youtu.be/_900EwYcZ5s?si=vR8M6J4y93m9hyZp">"The Weird World of Saturn RPGs"</a> introduced me to this game) 

## **Release Changelog**

- **Version 1.0. (xxxxx/2026)**
  - Initial release


