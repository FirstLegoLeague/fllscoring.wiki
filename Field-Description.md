# Rationale for field description file

Every year there is a new Challenge, containing a new playing field and missions. Including each new field description in the code would create a need for yearly updates, by people familiar with the code. By keeping it as a separate data file anybody can assist in creating new field descriptions. It even allows for organising a tournament using a field you designed yourself.


# Overview

The information in the description is used for two main purposes:

* Letting the system calculate scores
* Generating a scoring form with which to input scores

The scoring form is used by referees to note down the state of the field at the end of a match. This state is divided into multiple missions. Each missions contains one or more so-called "observables" and one or more scoring rules.

An "observable" is a question about what the field looks like and a corresponding set of possible answers. The scoring rules use the chosen answers to determine how many points are awarded for that mission. If an electronic version of the scoring form is used, it can immediately show the score awarded for each mission. The total score is simply the sum of the scores for all missions.

The remainder of this document describes the file format in detail. It is mainly aimed at people who want to use the file and have to be able to read it. However, some important notes to people who want to create such a file are included as well. One general guideline when writing a field description is to always copy the contents for attributes called "descriptions" verbatim from the official scoring form provided by FIRST. This is a vital because tiny changes in wording can cause dramatic changes in meaning and we have to score all events equally.


# Specification of field description file

The field description is provided to the system as an XML file. At the highest level, this contains a single element "fll" (without any attributes). This contains an element "season" and any number of "mission" elements.

## Season element

The "season" element simply documents for which FLL season this is the definition. It has attributes "year" and "description". No strict formatting rules have been specified, as these are only used for display to users.

## Mission element

Each "mission" has an attribute "description" for display to the referee and team members. It further contains "objective", "constraint" and "score" elements. All of these appear zero or more times, but in practice almost all missions will contain at least one objective and at least one score.

### Objective element

All objectives have an "id" attribute. This is used to refer to it in other parts of the file, but is not visible to users. The ID is required to be unique (within the file) and recommended to be short yet descriptive. Each objective also has a "description" attribute for display to users and a "type" attribute. Currently three types have been defined: "yesno", "number" and "enum".

* When "yesno" is chosen, no further attributes or child elements are used; the scoring form shows two options: "yes" and "no".
* When "number" is chosen, two more attributes, "min" and "max" are used to define the range of answers (note the range is inclusive of the min and max values).
* When "enum" (short for "enumeration") is chosen, the possible values are listed by two or more child elements of type "option". Each of these contains an "id" and a "description" attribute.

Both the "yesno" type and the "number" type are effectively just shorthand for enumerations; they exist because they are very common (almost all objectives are of this type; very few explicit enumerations are used) and would take much more work to write out in full enum notation.

### Constraint element

In some cases, not all combinations of values are actually possible. For instance, there could be (yes/no) questions "Is object X in position Y?" and "Is object X in position Z?". While we cannot make sure the referee is entering correct answers, we can at least make sure they are entering answers which do not contradict one another; if both questions are answered with "yes", something must be wrong.

A constraint element has one attribute, "message", which is the error message shown to a user when impossible input is detected. In the above example this could for instance be "Object X cannot be in Y and in Z at the same time.".

Each constraint element contains two or more child elements "condition" describing an impossible combination. These work exactly the same way as the constraint elements used within "score" elements.

### Score element

A score element has one attribute, "points", which is the number of points awarded to a team when the given objective is accomplished. It also has at least one child element "condition" describing what needs to be done in order to complete the objective.

Each condition element has two attributes, "id" and "value". The ID is the name of any objective, whereas the value is one of the possible value the named objective can take. For the three types of objective, these values are possible:

* A "yesno" objective can be either "yes" or "no".
* A "number" objective can be any of the numbers in its range. For instance when min="1" and max="3" are chosen, the possible values are "1", "2" and "3".
* An "enum" objective can be any of the values defined by its child elements.

Note that all score elements are treated separately. If reaching a goal earns 20 points, whereas reaching both the goal and a bonus goal earns 50 points, the following will **NOT** work as intended:

```XML
<score points="20">
    <objective id="goal"      value="yes" />
</score>
<score points="50">
    <objective id="goal"      value="yes" />
    <objective id="bonusgoal" value="yes"  />
</score>
```

The problem here is that, when both the regular goal and the bonus goal have been accomplished, both scores will be awarded, giving a total of 70 points. One solution would be to calculate how many bonus points need to be awarded:

```XML
<score points="20">
    <objective id="goal"      value="yes" />
</score>
<score points="30">
    <objective id="goal"      value="yes" />
    <objective id="bonusgoal" value="yes"  />
</score>
```

But the recommended way is to only award the 20 points when the bonus goal has **not** been accomplished:

```XML
<score points="20">
    <objective id="goal"      value="yes" />
    <objective id="bonusgoal" value="no"  />
</score>
<score points="50">
    <objective id="goal"      value="yes" />
    <objective id="bonusgoal" value="yes" />
</score>
```

To the user there will be no visible difference between the last two options, but the final one is probably easier to read for another person looking at the file itself.

# Example

As an example of a complete challenge file, here is the description for the "Senior Solutions" challenge from 2012:

```XML
<fll>

    <season year="2012" name="Senior Solutions" />

    <mission description="Flexibility">
        <objective id="yellowloops" description="Yellow Loops in Base" type="number" min="0" max="2" />
        <!--
            The following could be added, but it'd serve no purpose:
            <score points="0">
                <condition id="yellowloops" value="0" />
            </score>
        -->
        <score points="20">
            <condition id="yellowloops" value="1" />
        </score>
        <score points="40">
            <condition id="yellowloops" value="2" />
        </score>
    </mission>

    <mission description="Medicine">
        <objective id="meds" description="Green in Base, Orange Not Moved" type="yesno" />
        <score points="25">
            <condition id="meds" value="yes" />
        </score>
    </mission>

    <mission description="Helping Animals">
        <objective id="animals" description="Dog in Base" type="yesno" />
        <score points="20">
            <condition id="animals" value="yes" />
        </score>
    </mission>

    <mission description="Wood work">
        <objective id="chairbase"  description="Chare Repaired and in Base"     type="yesno" />
        <objective id="chairtable" description="Chare Repaired and under Table" type="yesno" />
        <constraint message="Chair cannot be in base AND under the table.">
            <condition id="chairbase"  value="yes" />
            <condition id="chairtable" value="yes" />
        </constraint>
        <score points="15">
            <condition id="chairbase"  value="yes" />
        </score>
        <score points="25">
            <condition id="chairtable" value="yes" />
        </score>
    </mission>

    <mission description="Videophone">
        <objective id="flags" description="Flags Fully Upright" type="number" min="0" max="2" />
        <score points="20">
            <condition id="flags" value="1" />
        </score>
        <score points="40">
            <condition id="flags" value="2" />
        </score>
    </mission>

    <mission description="Quilts">
        <objective id="quiltsblue"   description="Blue Squares Touch Target" type="number" min="0" max="2"   />
        <objective id="quiltsorange" description="Orange Squares Touch Target" type="number" min="0" max="2" />
        <score points="15">
            <condition id="quiltsblue" value="1" />
        </score>
        <score points="30">
            <condition id="quiltsblue" value="2" />
        </score>
        <score points="30">
            <condition id="quiltsorange" value="1" />
        </score>
        <score points="60">
            <condition id="quiltsorange" value="2" />
        </score>
    </mission>

    <mission description="Cooperation and Recognising Similarities">
        <objective id="coop" description="Dials on Both Fields are Parallel" type="yesno" />
        <score points="45">
            <condition id="coop" value="yes" />
        </score>
    </mission>

    <mission description="Ball Game">
        <objective id="ballcount" description="Balls on Rack" type="number" min="0" max="7" />
        <objective id="ballmiddle" description="Middle Ball" type="enum">
            <option id="your" description="Yours" />
            <option id="them" description="Theirs" />
            <option id="none" description="Neither" />
        </objective>
        <constraint message="If no balls are left, the middle ball must be 'Neither'.">
            <condition id="ballcount"  value="0"    />
            <condition id="ballmiddle" value="your" />
        </constraint>
        <constraint message="If no balls are left, the middle ball must be 'Neither'.">
            <condition id="ballcount"  value="0"    />
            <condition id="ballmiddle" value="them" />
        </constraint>
        <constraint message="When some, but not all, balls are left, the middle ball cannot be 'Neither'.">
            <condition id="ballcount"  value="1"    />
            <condition id="ballmiddle" value="none" />
        </constraint>
        <constraint message="When some, but not all, balls are left, the middle ball cannot be 'Neither'.">
            <condition id="ballcount"  value="2"    />
            <condition id="ballmiddle" value="none" />
        </constraint>
        <constraint message="When some, but not all, balls are left, the middle ball cannot be 'Neither'.">
            <condition id="ballcount"  value="3"    />
            <condition id="ballmiddle" value="none" />
        </constraint>
        <constraint message="When some, but not all, balls are left, the middle ball cannot be 'Neither'.">
            <condition id="ballcount"  value="4"    />
            <condition id="ballmiddle" value="none" />
        </constraint>
        <constraint message="When some, but not all, balls are left, the middle ball cannot be 'Neither'.">
            <condition id="ballcount"  value="5"    />
            <condition id="ballmiddle" value="none" />
        </constraint>
        <constraint message="When some, but not all, balls are left, the middle ball cannot be 'Neither'.">
            <condition id="ballcount"  value="6"    />
            <condition id="ballmiddle" value="none" />
        </constraint>
        <constraint message="If all balls are left, the middle ball must be 'Neither'.">
            <condition id="ballcount"  value="7"    />
            <condition id="ballmiddle" value="your" />
        </constraint>
        <constraint message="If all balls are left, the middle ball must be 'Neither'.">
            <condition id="ballcount"  value="7"    />
            <condition id="ballmiddle" value="them" />
        </constraint>
        <score points="10">
            <condition id="ballcount"  value="1"    />
        </score>
        <score points="20">
            <condition id="ballcount"  value="2"    />
        </score>
        <score points="30">
            <condition id="ballcount"  value="3"    />
        </score>
        <score points="40">
            <condition id="ballcount"  value="4"    />
        </score>
        <score points="50">
            <condition id="ballcount"  value="5"    />
        </score>
        <score points="60">
            <condition id="ballcount"  value="6"    />
        </score>
        <score points="70">
            <condition id="ballcount"  value="7"    />
        </score>
        <score points="60">
            <condition id="ballmiddle" value="your" />
        </score>
    </mission>

    <mission description="Gardening">
        <objective id="plants" description="Base of Plants Touch Target" type="yesno" />
        <score points="25">
            <condition id="plants" value="yes" />
        </score>
    </mission>

    <mission description="Stove">
        <objective id="stove" description="All Burners are Black" type="yesno" />
        <score points="25">
            <condition id="stove" value="yes" />
        </score>
    </mission>

    <mission description="Bowling">
        <objective id="pins" description="Pins Hit" type="number" min="0" max="6" />
        <score points="7" >
            <condition id="pins" value="1" />
        </score>
        <score points="14">
            <condition id="pins" value="2" />
        </score>
        <score points="21">
            <condition id="pins" value="3" />
        </score>
        <score points="28">
            <condition id="pins" value="4" />
        </score>
        <score points="35">
            <condition id="pins" value="5" />
        </score>
        <score points="60">
            <condition id="pins" value="6" />
        </score>
    </mission>

    <mission description="Transitions">
        <objective id="platformslanted" description="Robot Only Touches Slanted Platform" type="yesno" />
        <objective id="platformbalanced" description="Robot Only Touches Balanced Platform" type="yesno" />
        <objective id="platformclear" description="Platform Only Touches Robot and Mat" type="yesno" />
        <constraint message="Platform cannot be slanted AND balanced.">
            <condition id="platformslanted"  value="yes" />
            <condition id="platformbalanced" value="yes" />
        </constraint>
        <score points="45">
            <condition id="platformslanted"  value="yes" />
            <condition id="platformclear"    value="yes" />
        </score>
        <score points="65">
            <condition id="platformbalanced" value="yes" />
            <condition id="platformclear"    value="yes" />
        </score>
    </mission>

    <mission description="Strength Training">
        <objective id="strength" description="Weight raised" type="enum">
            <option id="low" description="Low" />
            <option id="high" description="High" />
            <option id="none" description="Not Done" />
        </objective>
        <score points="15">
            <condition id="strength" value="low"  />
        </score>
        <score points="25">
            <condition id="strength" value="high" />
        </score>
    </mission>

    <mission description="Cardio Training">
        <objective id="dialbig"   description="Dial Big Step"   type="number" min="1" max="9" />
        <objective id="dialsmall" description="Dial Small Step" type="number" min="0" max="5" />

        <constraint message="When Big Dial is on 9, Small Dial can only be on 0.">
            <condition id="dialbig"   value="9" />
            <condition id="dialsmall" value="1" />
        </constraint>
        <constraint message="When Big Dial is on 9, Small Dial can only be on 0.">
            <condition id="dialbig"   value="9" />
            <condition id="dialsmall" value="2" />
        </constraint>
        <constraint message="When Big Dial is on 9, Small Dial can only be on 0.">
            <condition id="dialbig"   value="9" />
            <condition id="dialsmall" value="3" />
        </constraint>
        <constraint message="When Big Dial is on 9, Small Dial can only be on 0.">
            <condition id="dialbig"   value="9" />
            <condition id="dialsmall" value="4" />
        </constraint>
        <constraint message="When Big Dial is on 9, Small Dial can only be on 0.">
            <condition id="dialbig"   value="9" />
            <condition id="dialsmall" value="5" />
        </constraint>

        <score points="-60">
            <condition id="dialbig"   value="1" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="-55">
            <condition id="dialbig"   value="1" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="-50">
            <condition id="dialbig"   value="1" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="-45">
            <condition id="dialbig"   value="1" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="-40">
            <condition id="dialbig"   value="1" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="-35">
            <condition id="dialbig"   value="1" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="-30">
            <condition id="dialbig"   value="2" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="-25">
            <condition id="dialbig"   value="2" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="-20">
            <condition id="dialbig"   value="2" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="-15">
            <condition id="dialbig"   value="2" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="-10">
            <condition id="dialbig"   value="2" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="-5">
            <condition id="dialbig"   value="2" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="0">
            <condition id="dialbig"   value="3" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="5">
            <condition id="dialbig"   value="3" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="10">
            <condition id="dialbig"   value="3" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="15">
            <condition id="dialbig"   value="3" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="20">
            <condition id="dialbig"   value="3" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="25">
            <condition id="dialbig"   value="3" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="30">
            <condition id="dialbig"   value="4" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="35">
            <condition id="dialbig"   value="4" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="40">
            <condition id="dialbig"   value="4" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="45">
            <condition id="dialbig"   value="4" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="50">
            <condition id="dialbig"   value="4" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="55">
            <condition id="dialbig"   value="4" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="60">
            <condition id="dialbig"   value="5" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="63">
            <condition id="dialbig"   value="5" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="66">
            <condition id="dialbig"   value="5" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="69">
            <condition id="dialbig"   value="5" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="72">
            <condition id="dialbig"   value="5" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="75">
            <condition id="dialbig"   value="5" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="78">
            <condition id="dialbig"   value="6" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="91">
            <condition id="dialbig"   value="6" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="94">
            <condition id="dialbig"   value="6" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="97">
            <condition id="dialbig"   value="6" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="100">
            <condition id="dialbig"   value="6" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="103">
            <condition id="dialbig"   value="6" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="106">
            <condition id="dialbig"   value="7" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="107">
            <condition id="dialbig"   value="7" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="108">
            <condition id="dialbig"   value="7" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="109">
            <condition id="dialbig"   value="7" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="110">
            <condition id="dialbig"   value="7" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="111">
            <condition id="dialbig"   value="7" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="112">
            <condition id="dialbig"   value="8" />
            <condition id="dialsmall" value="0" />
        </score>
        <score points="113">
            <condition id="dialbig"   value="8" />
            <condition id="dialsmall" value="1" />
        </score>
        <score points="114">
            <condition id="dialbig"   value="8" />
            <condition id="dialsmall" value="2" />
        </score>
        <score points="115">
            <condition id="dialbig"   value="8" />
            <condition id="dialsmall" value="3" />
        </score>
        <score points="116">
            <condition id="dialbig"   value="8" />
            <condition id="dialsmall" value="4" />
        </score>
        <score points="117">
            <condition id="dialbig"   value="8" />
            <condition id="dialsmall" value="5" />
        </score>

        <score points="118">
            <condition id="dialbig"   value="9" />
            <condition id="dialsmall" value="0" />
        </score>
    </mission>

</fll>
```
