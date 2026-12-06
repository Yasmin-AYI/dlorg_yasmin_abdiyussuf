# dlorg_yasmin_abdiyussuf - Downloads organizer i bash

dlorg är en nerladdningsorganiserare i bash-script. Den bevakar mappen "Hämtningar" och sorterar nya filer till rätt undermapp.

## Innehållet i repot

- dlorg - Scriptet
- .gitignore - till för att ignorera tillfälliga filer från vim
- README.md - Min dokumentation 
- images - Mina screenshots till uppgifterna (0-2)

Användning:

inotify-tools behöver vara installerat för att dlorg ska kunna användas (se Uppgift 0).

Scriptet hämtas genom att man klonar repot: 

```bash
git clone git@github.com:Yasmin-AYI/dlorg_yasmin_abdiyussuf.git
cd dlorg_yasmin_abdiyussuf
```

Sedan kan man starta dlorg i repo-mappen: 

```bash
./dlorg
```

Då jag skapade en symbolik länk kan man istället för hela sökvägen skriva bara dlorg i vilken mapp man vill (se Uppgift 1).

Under tiden dlorg körs bevakar det mappen Hämtningar och sorterar alla filer. Scriptet försätter sitt arbete tills man stoppar den med ctrl+ C. 
  
## Uppgift 0: Förberedelser

Jag började med att skapa ett nytt repo på GitHub och klonade det till min VM med SSH. Efter det skapade jag en .gitignore som är till för att ignorera vim-filer, så att de inte hamnar på GitHub.

Därefter började jag skapa dlorg-filen med nano. Första raden i scriptet är #!/bin/bash. Detta kallas en shebang och talar om att scriptet körs med bash. Med chmod +x gjorde jag scriptet körbart. Med ls -la kan man se att rättigheterna är rwxr-xr-x. Det är tre grupper som betyder att jag som ägaren kan köra filen, ändra filen och läsa filen, men alla andra kan bara läsa och köra den.

<img width="257" height="75" alt="01_ls_la" src="https://github.com/user-attachments/assets/78a6d2be-dd28-4758-8a3d-1b68813e0901" />

För att kunna bevaka mappen behövde jag installera inotify-tools. inotify-tools finns inte i Oracle Linux:s standardförråd. För att installera inotify-tools och tmux installerade jag först EPEL-förrådet.

```bash
sudo dnf install oracle-epel-release-el10
sudo dnf install inotify-tools tmux
```

## Uppgift 1: Scriptet dlorg

Scriptet dlorg är byggt i fem delar:

1. Variabeln DOWNLOADS - Till för att spara sökvägen till Hämtningar, detta för att slippa skriva om den flera gånger. ($HOME/Hämtningar)
2. Funktionen sort_file - Sorterar filerna utifrån deras ändelse med hjälp av case, så att de hamnar i rätt mapp. Filer med ändelsen .pdf hamnar i pdfs, .png och .jpg hamnar i images och .txt hamnar i text. Mapparna archives, videos och music har jag själv skapat.
3.  mkdir -p och mv&&echo - Om mappen inte finns skapar mkdir -p den. mv flyttar filer och && gör så att meddelandet "Flyttade" skrivs ut bara om flytten lyckades.
4.  for-loopen - Går igenom filerna som finns i mappen och sorterar dem när scriptet startar, [ -f ] är till för att se till att bara filer sorteras.
5.  inotifywait och while-loopen - inotifywait bevakar mappen och varje gång den hittar ett nytt filnamn skickar den filnamnet till while-loopen. While-loopen anropar sort_file.
    - moved_to: att en fil flyttas in
    - close_write: ny fil skrivits klart
    - -m: bevakar den hela tiden
    - -q: den är tyst

Före tillägget av bevakningen testade jag om funktionen funkade som den skulle med en testfil, test.pdf, för att se att den hamnade i rätt mapp.

<img width="334" height="115" alt="02_sort_file_test" src="https://github.com/user-attachments/assets/c1b14d3b-1f61-45c5-bbe1-5c686fd805ee" />


För att kunna skriva dlorg i vilken mapp som helst skapade jag en symbolisk länk i ~/.local/bin. 

```bash
ln -s "$PWD/dlorg" ~/.local/bin/dlorg
```

## Uppgift 2: Test med tmux

Med hjälp av tmux delade jag terminalen i två rutor. I höger ruta skapade jag sju filer i mappen Hämtningar med touch. Kommandot tree visar att alla filer hamnade i rätt mapp. I vänster ruta körde jag dlorg, där visar dlorg varje flyttad fil. dlorg sorterar filerna som skapades med touch.

<img width="613" height="231" alt="03_tmux_touch" src="https://github.com/user-attachments/assets/5d7885ab-aff8-4f8a-85f9-9c4abef41c8c" />


Efter detta testade jag mv. I hemmappen skapade jag tre nya filer och flyttade över dem till Hämtningar. dlorg sorterade även dem direkt. För filen lista.zip skapades en ny mapp automatiskt. Detta visar att scriptet kan fånga upp och flytta nya filer men även filer som flyttas in.

<img width="649" height="323" alt="04_tree_mv" src="https://github.com/user-attachments/assets/46f56eb4-cbc7-4969-a273-e7f95b5cfcda" />


## Användning av AI

I denna labb användes AI som ett bollplank för frågor samt felsökning.

- Jag skrev koden själv i nano, men fick hjälp av AI när jag fastnade.
- AI hjälpte felsöka (tex, när jag försökte pusha till GitHub och fick ett felmeddelande om mejlskydd).
- AI gav mig feedback på min README.
  


