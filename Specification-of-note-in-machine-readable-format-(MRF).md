# Overview
Mainly used in `.txt` or `.json` file.  
All are written with Latin alphabets and some symbols.(= and /)  
Notes are saved as an array-type object.  

## Element
A file is composed of five elements: black player, red player, first player's color, season, and note.

## Movement
Transcribe movements according to the Japan Cetkaik Association's website. (For notation rule,  cf. [here](https://sites.google.com/view/cet2kaik/the-standardized-rule-in-english/notation-system?authuser=0))

## Declaration
The declaration (*taxt* and *tymor*) is added after the movement, with '=' between them. (ex. "zaiVziza2=tymor")  

## Hands
The hands are added after the declaration, with '=' between them.  
Each hand's name is an acronym of the pieces comprising the hand. (ex. The Culture -> GSO, The Attack -> HAP)  
Pieces are sorted in descending order according to the number corresponding to the piece. (cf. [here](https://sites.google.com/view/cet2kaik/%E7%B4%99%E6%9C%BA%E6%88%A6?authuser=0))  
Every hand is separated from another with a '/' between.  

Special hands have a different naming style from that of normal hands.   
If a hand satisfies "The Flash", add 'F' to the hand as a prefix. (ex. The Army (Flash) -> FGPP)  
Hands that are worth negative points are expressed only by its point. (ex. The Stepping -> -5, The Futile Move -> -3)  

## Comment
A comment is usually allowed only when a human error happens and it has some serious effect on the game system.  
(ex. Overrated or Overlooked hand, mistook the move of the score)  
A comment is an independent element in the `note` array-object, and added to the last of `note` array-object as a string-object.  
To show the element is a comment, put an `_`(underscore) in front.  
After describing the error, write the correct information.
```
    ~,
    "_Overrated FHAP. (actually HAP)",
    ~
```

## Sample
```
{
    "black":"kuai1",
    "red":"iei2",
    "first":"red",
    "season":"summer",
    "note":[
        "meAxeze3",
        "mauAmaimy1",
        "zoMnine",
        "ziaKxiacau",
        "caCcizo4",
        "zaiVzo",
        "ziVzo"
        "caiPcy",
        "BVzi",
        "myAmima2",
        "paOma",
        "pauScaucai",
        "zoVto",
        "miaHxaito4=tymor",
        "tiPto3",
        "caiScixe1=taxt=FHCV/HT"
    ]
}
```