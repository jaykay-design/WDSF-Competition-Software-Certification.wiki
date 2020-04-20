To avoid manipulation of an adjudicators marks and ranks during the process of publishing them to the WDSF website each adjudicator must be presented with a scoring check sum.

The scoring check sum is a single integer value calculated for each round of a competition. So for a competition with rounds 1, Re-Dance, 2, 3, 4 and final the adjudicator would receive 6 numbers.

## Check sum generation

### For rounds with marks

For each dance calculate the SHA1 digest from the couple's start number joined in ascending ordered who has received a mark by the adjudicator.  
Calculate the SHA1 digest of the all dance's digests joined in ascending order of the dance's name.  
The check sum is the unsigned integer of the last 2 bytes (Big-endian) in the resulting digest mod 10000.

Example for adjudicator "John Doe" in round 1:

Marks for couples in round X

Waltz: 100, 138, 127 = sha1("100**127**138") = <span>dc2f1ee01ba5c2509b92a68ae18737f1bd70fba0</span>  
Tango: 111, 102, 175 = sha1("102**111**175") = <span>78d5ab3ce054452a8a448b9849b47cf8364a51b2</span>  
Quickstep: 171, 198, 187 = sha1("171**187**198") = <span>929be86ee240bc4aa4781b23acb01e883d3384e2</span>

Order of dances = **Q**uickstep **T**ango **W**altz

sha1(<span>929be86ee240bc4aa4781b23acb01e883d3384e2</span>**78d5ab3ce054452a8a448b9849b47cf8364a51b2**<span>dc2f1ee01ba5c2509b92a68ae18737f1bd70fba0</span>) = fd2213389448c395acb2aa1aefb20cc04d18**275a**


**Join hashes binary not as strings!**


Checksum for "John Doe" in round 1 = 275a (10074) mod 10000 = **74**

Attention! Do not count marks of couples which were set (star rule) as marks.

### For scating final rounds

For each dance calculate the SHA1 digest from the couple's start number joined in ascending order of the rank given by an adjudicator.  
Calculate the SHA1 digest of the all dance's digests joined in ascending order of the dance's name.  
The check sum is the unsigned integer of the last 2 bytes (Big-endian) in the resulting digest mod 10000.

Example for adjudicator "John Doe":

Ranks for couples in round X

Waltz:1:100, 2:138, 3:127 = sha1("100**138**127") = a2a8908a26f3c5069f3bfe53ae75f3a2121ae33b  
Tango: 1:111, 2:102, 3:175 = sha1("111**102**175") = 086bbcd1cbf8861990da1eb95e17e09e3d43b0b5  
Quickstep: 1:171, 2:198, 3:187 = sha1("171**198**187") = <span>04c3c852fbef6e0ed6f6e2dd89afdd1e5c6901ad</span>

Order of dances = **Q**uickstep **T**ango **W**altz

sha1(<span>04c3c852fbef6e0ed6f6e2dd89afdd1e5c6901ad</span>**086bbcd1cbf8861990da1eb95e17e09e3d43b0b5**<span>a2a8908a26f3c5069f3bfe53ae75f3a2121ae33b</span>) = ed70347df83d51a620e138c0284ce30b208f**0ad8**

**Join hashes binary not as strings!**


Checksum for "John Doe" in final round = 0ad8 (2776) mod 10000 = **2776**

### For Judging System 2 rounds

For each dance calculate the SHA1 digest from the couple's start number followed by the score joined in ascending ordered of the start number the adjudicator has given.  
Calculate the SHA1 digest of the all dance's digests joined in ascending order of the dance's name.  
The check sum is the unsigned integer of the last 2 bytes (Big-endian) in the resulting digest mod 10000.

Example for adjudicator "John Doe" in final round:

Scores for couples in round X

Waltz: 100: 8.75, 187:7.5, 171:9 = sha1("1008.75**1719**1877.5") = <span>a44de6a8dfceb50a9daec8bbd6396978922b89dc</span>  
Tango: 100: 8.5, 187: 9.5, 171:7.25 = sha1("1008.5**1879.5**1717.25") = <span>c761c665d845ee817bc0dd762236f80d71c8e839</span>  
Quickstep: 100: 7.5, 187: 9, 171:6.25 = sha1("1007.5**1879**1716.25") = <span><span>ea84c0bce571cc908c8de232d286bb9ff1b211e1</span></span>

Order of dances = **Q**uickstep **T**ango **W**altz

sha1(ea84c0bce571cc908c8de232d286bb9ff1b211e1**<span>c761c665d845ee817bc0dd762236f80d71c8e839</span>**<span>a44de6a8dfceb50a9daec8bbd6396978922b89dc</span>) = 4f14ed8186878b69c54dd84873ada53beac6**ea49**

**Join hashes binary not as strings!**

Checksum for "John Doe" in final round = ea49 (59977) mod 10000 = **9977**

## Checksum security

The check sum must be calculated on the adjudicator's PDA and show immediately after completion of the round.

The check sums must persists on the device until the end of an event so they can be compared to the checksum agreement form (see below) without having to be noted on any other document.

See [this diagram](attachments/18251778/18841620.pdf) for a general idea of implementation.

## Checksum verification

The adjudicator can verify that his or her marks have been published unmodified by visiting the competition page on the WDSF website. The "Adjudicators" sub menu of a competition provides the checksum in the "Verification" column.

## Checksum agreement

All people involved in handling the checksum must agree on them.

The agreement should be formalized at the end of an event by a print-out in the following format:

----------------------------------------------------------------------------------------------------------

# WDSF Scoring check sums for [name of adjudicator] at [name of event]

## WDSF Open Adult Latin [date of competition]

1:2517, R:2216, 2:2318, 3:2213, 4:1198, 5:871, 6:834, 7:712, F:998

## WDSF Open Youth Standard [date of competition]

1:2517, R:2216, 2:2318, 3:2213, 4:1198, 5:871, 6:834, 7:712, F:998

…

Chairperson Scrutiny Adjudicator

[signature] [signature] [signature]

[Name of Chairperson] [Name of Scrutiny] [Name of Adjudicator]

----------------------------------------------------------------------------------------------------------

Copies of this agreement must be provided to each involved party.



## Attachments:


[Visio-Handling of checksums on devices.vsd.pdf](attachments/18251778/18841620.pdf)
