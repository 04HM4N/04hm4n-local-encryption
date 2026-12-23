# local encryption in the browser

my first project for hack club explorables.

the question is: what if a website could save your data, but could not read it?

normally the server encrypts everything, so the server has the key and can read it. in this project the browser does the encryption instead.

there are 5 small demos on the page:

1. send a message with no encryption and see what the server gets
2. shift cipher with a slider, and a button that tries all 25 keys
3. xor with a key, lock and unlock
4. server encryption vs browser encryption, and where the key is
5. real aes-256-gcm lock and unlock with the crypto built into the browser

## what it is made with

plain html, css and javascript in a single `index.html`. no libraries, no framework, no build step, nothing to install.

## how to run it

open `index.html` in your browser. done.

or start a small local server in the folder:

    python3 -m http.server 8000

then open http://localhost:8000

## live version

https://manoah.hackclub.app/

## where the code is

this repository. the same files are on my site under https://manoah.hackclub.app/src/

## some notes

- nothing gets sent anywhere and nothing is saved
- the aes demo needs the web crypto api. it works on https or localhost. on file:// it also works in most browsers
- for aes it makes a key from your password with pbkdf2 (sha-256, 150000 rounds) and a random salt. then it uses aes-gcm with a random iv. so a wrong password just fails
- section 4 uses xor to show where the key goes. its not real aes
- there are no images in the project

## how i used ai

freebuff, an ai coding assistant, helped me with the code. all of the text on the page is my own writing. i went through everything, tested each demo in the browser and changed the parts i did not like.

## credits

made by 04hm4n for hack club explorables. the idea came from the explorables tutorial on explorables.hackclub.com. i did not copy code or images from anywhere.
