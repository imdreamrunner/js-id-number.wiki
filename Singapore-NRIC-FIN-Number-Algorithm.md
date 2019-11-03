The [National Registration Identity Card](https://en.wikipedia.org/wiki/National_Registration_Identity_Card) is the identity document in use in Singapore.

## Format

```
#0000000@
```

* `#` is a letter that can be "S", "T", "F" or "G" depending on the status of the holder.
* 0000000 is a 7 digit serial number assigned to the document holder.
* @ is the checksum letter calculated with respect to # and 0000000.

## Algorithm

Please check our implementation [here](https://github.com/imdreamrunner/js-id-number-validator/blob/master/src/sg.ts).