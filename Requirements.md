
# Instructions

All requirements marked as "must" must be implemented. If one ore more are not implemented, the software cannot be certified.

Requirements marked as "should" do not need to be implemented for a certification but are recommendations.

Requirements marked as "action" describe additional information that must be provided prior the certification.

You can download this table as an [Excel document](https://github.com/jaykay-design/WDSF-Competition-Software-Certification/raw/master/documents/WDSF%20scrutiny%20software%20certification.xlsx).

<table>

<tr>

<td>

**No.**

</td>

<td>

**Description**

</td>

<td>

**Prio**

</td>

</tr>

<tr>

<td>

1

</td>

<td>

Security

</td>

<td></td>

</tr>

<tr>

<td>

1.1

</td>

<td>

It must be possible to prevent the scrutineer to change markings

</td>

<td>

must

</td>

</tr>

<tr>

<td>

1.2

</td>

<td>

Only the chairman should be able to unlock the software to change markings by entering a PIN/Password

</td>

<td>

must

</td>

</tr>

<tr>

<td>

1.3

</td>

<td>

The chairman must be able to set the password before the event, the password might not be stored in clear letters

</td>

<td>

must

</td>

</tr>

<tr>

<td>

1.4

</td>

<td>

It must be possible to create a backup of all data during a competition (e.g. no files locked by the software)

</td>

<td>

must

</td>

</tr>

<tr>

<td>

1.5

</td>

<td>

Please provide information if any other security related features are implemented

</td>

<td>

action

</td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>

2

</td>

<td>

Calculation / Skating

</td>

<td></td>

</tr>

<tr>

<td>

2.1

</td>

<td>

The software must proof to calculate the skating system correct. WDSF will provide test-cases for this

</td>

<td>

must

</td>

</tr>

<tr>

<td>

2.2

</td>

<td>

The software must implement skating rules 1-11

</td>

<td>

must

</td>

</tr>

<tr>

<td>

2.3

</td>

<td>

The software must support the WDSF rules, in specific Redance, Star-Couples, disqualification

</td>

<td>

must

</td>

</tr>

<tr>

<td>

2.4

</td>

<td>

Calculation of places must be according to the WDSF rules

</td>

<td>

must

</td>

</tr>

<tr>

<td>

2.5

</td>

<td>

The software must support an entry mode for marks "after each dance, single marking" where from each judge and dance the single marking per dance can be entered (not only the sum)

</td>

<td></td>

</tr>

<tr>

<td>

2.6

</td>

<td>

In WDSF competitions, only the marks enter mode single per dance should be allowed

</td>

<td>

should

</td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>

3

</td>

<td>

Print-Outs

</td>

<td></td>

</tr>

<tr>

<td>

3.1

</td>

<td>

The software must be able to print out a list of couples dancing

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.2

</td>

<td>

The software must be able to print out the round drawing sorted by heats and then by numbers

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.3

</td>

<td>

The software should be able to print the round drawing ordered by couples showing what head of what dance they are dancing

</td>

<td></td>

</tr>

<tr>

<td>

3.4

</td>

<td>

The software must be able to print the markings of a round

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.5

</td>

<td>

The software must be able to print a list with names and places of couples dropped out (Ordered by place)

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.6

</td>

<td>

The software must be able to print empty judging sheets with the numbers of couples dancing

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.7

</td>

<td>

The number of couples must be in ascending order

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.8

</td>

<td>

the numbers can be sorted by heats (first heads, then numbers ascending)

</td>

<td>

should

</td>

</tr>

<tr>

<td>

3.9

</td>

<td>

All printouts must be in English language and in Latin characters

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.10

</td>

<td>

The software must be able to print a list of officials (Adjudicator, Chairman, …)

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.11

</td>

<td>

The software must be able to print the results of the qualification rounds (places, marks)

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.12

</td>

<td>

The software must be able to print the results, calculation and skating table of a final

</td>

<td>

must

</td>

</tr>

<tr>

<td>

3.13

</td>

<td>

The software must be able to print a list of couples that are missing/excused

</td>

<td>

must

</td>

</tr>

<tr>

<td >3.14</td>

<td >

The software must be able to print scoring checksum reports containing spaces for 3 signatures (adjudicator, scrutiny and chairperson) in 3 copies.

The print out must contain all information neccesary to identify the competition, adjudicator, scrutiny and chairperson without doubt.

</td>

<td >must</td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>

4

</td>

<td>

Data Export

</td>

<td></td>

</tr>

<tr>

<td>

4.1

</td>

<td>

The software must support the WDSF API for result transmitting

</td>

<td>

must

</td>

</tr>

<tr>

<td>

4.2

</td>

<td>

The software should provide a functionality to export results as html

</td>

<td>

should

</td>

</tr>

<tr>

<td>

4.3

</td>

<td>

Missing Couples have to be transmitted using the API (see 5.11)

</td>

<td>

must

</td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>

5

</td>

<td>

General

</td>

<td></td>

</tr>

<tr>

<td>

5.1

</td>

<td>

The software must be able to generate a round drawing random and separated for every dance

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.2

</td>

<td>

The software must be able to generate a round drawing random but all dances the same

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.3

</td>

<td>

The software must be able to generate a round drawing in fixed heats sorted by numbers

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.4

</td>

<td>

The order of dances must be changeable for WDSF Solo finals

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.5

</td>

<td>

The software must be able to support the rules of all relevant WDSF competitions

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.6

</td>

<td>

The software must support a Redance

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.7

</td>

<td>

The software must support disqualification according to the WDSF rules

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.8

</td>

<td>

The software must support seeded (star) couples

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.9

</td>

<td>

The software must support to freely specify the number of marks for the next round. This number must be printed on judging sheets

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.10

</td>

<td>

The user interface must be in English language and Latin characters

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.11

</td>

<td>

It must be possible to mark couples, that did not show up, as "missing" or "excused". Missing is a no-show without notice, excused is when the couple informed the scrutineer / organizer that they will not come

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.12

</td>

<td>

In WDSF International Open Competitions it must be possible to change the order of dances in the final (Solo dances)

</td>

<td>

must

</td>

</tr>

<tr>

<td>

5.13

</td>

<td>

A PDA solution is required for any WDSF competition

</td>

<td></td>

</tr>

<tr>

<td >5.14</td>

<td >The judges-signs (Typically A, B, C, ...) that are used in the competition and are printed on any document in the venue must correspondent to the the results transmitted to WDSF. To make this more understandable: At least one software uses letters A, B, C in all competitions as "internal" signs but sends the results with other signs "external signs". This might lead to confusion so the external and internal signs must be identically.</td>

<td ></td>

</tr>

<tr>

<td></td>

<td></td>

<td></td>

</tr>

<tr>

<td>

6

</td>

<td>

New Judging System 2.1

</td>

<td></td>

</tr>

<tr>

<td>

6.1

</td>

<td>

The support of the new judging system is optional. If support is implemented, the following requirements should be fulfilled

</td>

<td>

should

</td>

</tr>

<tr>

<td>

6.2

</td>

<td>

The software should be able to write the relevant data (judges, couples, heats) in the format used by the official WDSF judging software. For information on the format please see [https://bitbucket.org/signalkontor/wdsf-judging-client/wiki/Format_of_data](https://bitbucket.org/signalkontor/wdsf-judging-client/wiki/Format_of_data)

</td>

<td></td>

</tr>

<tr>

<td >6.3</td>

<td >The software should read back the results from the official WDSF judging software. The software should not calculate points itself but use the points and calculation provides by the WDSF software. This is because implementation details of the calculation might change in the future with short notice</td>

<td ></td>

</tr>

<tr>

<td >6.4</td>

<td >The software should support JS 2.1 where each judge judges only one component per couple</td>

<td ></td>

</tr>

<tr>

<td >6.5</td>

<td >The software should support JS 2.1 where each judge judges all components per couple (will be used in formation and show dance)</td>

<td ></td>

</tr>

<tr>

<td >6.6</td>

<td >The software should be aware that the number of components might change (for example in lower classes the choreography might not be judges)</td>

<td ></td>

</tr>

<tr>

<td ></td>

<td ></td>

<td ></td>

</tr>

<tr>

<td ></td>

<td ></td>

<td ></td>

</tr>

<tr>

<td>

7

</td>

<td>

Mobile Device Software

</td>

<td></td>

</tr>

<tr>

<td>

7.1

</td>

<td>

If the device crashes, there must be a way to recover the data

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.2

</td>

<td>

The language of the PDA must be at least English. Other languages can be supported.

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.3

</td>

<td>

It is required to let the judge sign after the each round

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.4

</td>

<td>

The signature must be placed on the printed judging sheets

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.5

</td>

<td>

The signature can also be digital, if the infrastructure for this can be provided

</td>

<td>

optional

</td>

</tr>

<tr>

<td>

7.6

</td>

<td>

The software can support 'Helpmarks' to remember a couple but not mark it

</td>

<td>

optional

</td>

</tr>

<tr>

<td>

7.7

</td>

<td>

If the mobile software supports helpmarks , those helpmarks must not be transformed to marks if the number of marked couples is lower than the requested number

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.8

</td>

<td>

The couples must be sorted by heats and then by numbers on the screen

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.9

</td>

<td>

The heats should be separated in pages to help the judge to find a couple. M<span>oving from heat to heat has to be clear and easy</span>

</td>

<td>

should

</td>

</tr>

<tr>

<td>

7.10

</td>

<td>

The judge must confirm his judgements after each dance

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.11

</td>

<td>

Once the judge has confirmed a dance he is not able to return to this dance

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.12

</td>

<td>

Until confirming the judge must be able to change any markings he set

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.13

</td>

<td>

Please provide information on how the system ensures that the complete markings are transferred to the PC

</td>

<td>

action

</td>

</tr>

<tr>

<td>

7.14

</td>

<td>

The user of a PDA has to be fixed by name or the using adjudicator has to select his name from the judges list. The competition being judges has to be identified by name at the screen

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.15

</td>

<td>

It must be possible to go back to previous heats within one dance

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.16

</td>

<td>

The screen must display information about the number of couples and the number of couples to bring back to the next round.

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.17

</td>

<td>

There has to be possibilities to give remember points if an adjudicator are not clear about the decision in the first moment

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.18

</td>

<td>

To go to the next dance shall be only possible if the right number of couples is selected to the next round

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.19

</td>

<td>

In a final to give one place more than one time must be clearly displayed as a mistake or disabled

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.20

</td>

<td>

In a final it must be possible to place more than one couple on the last place (if two or more couples stop dancing)

</td>

<td>

must

</td>

</tr>

<tr>

<td>

7.21

</td>

<td>

if a couple has to be added which was not registered but due to a fault of the organizer / scrutineer is not on the list, it must be possible to add this couple to the PDA's without any problems

</td>

<td>

must

</td>

</tr>

<tr>

<td>

<span style="color: rgb(0,0,0);">7.22</span>

</td>

<td>

<span style="color: rgb(0,0,0);">The software must calculate the checksum of the markings of a round and display this checksum to the judge.  
The data to calculate the checksum must be available on the device and not retrieved form a server.  
</span>

</td>

<td>

must

</td>

</tr>

<tr>

<td >7.23</td>

<td >If the mobile device is shared among multiple judges the checksums of all rounds must be recoverable by the judge at any time (the checksums must be stored encrypted by the judge's password on a server)</td>

<td >should</td>

</tr>

</tbody>

</table>


