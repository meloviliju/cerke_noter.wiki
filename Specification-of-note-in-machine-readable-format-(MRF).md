# Overview
Mainly used in `.txt` or `.json` file.  
All are written in Latin alphabet and some symbol.(= and /)  
Notes are saved as array-type object.  

## Element
Composed of five elements: black player, red player, first player's color, season, and note.

## Movement
Transcribe movements according to League's Site. (For notation rule,  cf. [here](https://sites.google.com/view/cet2kaik/the-standardized-rule-in-english/notation-system?authuser=0))

## Declaration
The declaration (taxt and tymor) is added after the movement inserting '=' between them. (ex. "zaiVziza2=tymor")  

## Hands
The hands are added after the declaration inserting '=' between them.  
Each hand's name is an acronym of each's component. (ex. The Culture -> GSO, The Attack -> HAP)  
Pieces are sorted in descending order according to each's number. (For piece's number, cf. [here](https://sites.google.com/view/cet2kaik/%E7%B4%99%E6%9C%BA%E6%88%A6?authuser=0))  
Every hand is separated from another with '/' between.  

Special hands have a different naming style from that of normal hands.   
If a hand satisfies "The Flash", add 'F' to the hand as a prefix. (ex. The Army (Flash) -> FGPP)  
Hands that worth negative points are expressed only by its point. (ex. The Stepping -> -5, The Futile Move -> -3)  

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
        "maiAmima2",
        "paOma",
        "pauScaucai",
        "zoVto",
        "miaHxaito4=tymor",
        "tiPto3",
        "caiScixe1=taxt=FHCV/HT"
    ]
}
```