# Translations
Some important words and their german/english translations:

|       German       |          English          | Additional info (in german) |
|:------------------:|:-------------------------:|:---------------------------:|
| Training           | activity                  | einzelnes Training          |
| Trainingsübersicht | training (log)            |                             |
| Sportart(en)       | (activity) type           |                             |
| Wettkampf          | race                      | nicht competition           |
| Trainingsplan      | training program          | oder plan/schedule?         |
| Herzfrequenz       | heart rate                | nicht pulse, kurz HR        |
| Maximalpuls        | maximal heart rate        | kurz: HRmax                 |
| Ruhepuls           | resting heart rate        | kurz: HRrest                |
| Runden             | laps                      |                             |
| Zwischenzeiten     | splits                    |                             |
| Strecke            | route                     |                             |
| Lauf ABC           | running drills            |                             |
| Trainingspunkte    | training points           | oder: intensity points?     |
| Rechenspiele       | experimental calculations |                             |
| Form               | shape                     | oder: form, trim?                   |
| Müdigkeit          | fatigue                   | ???                                 |
| Fitnessgrad        | fitness level             | ???                                 |
| Grundlagenausdauer | basic endurance           |                                     |
| Wochenkilometer    | kilometers per week       | auch: weekly kilometers             |
| Höhe               | altitude                  | Absolute Höhe an einem festen Punkt |
| Höhenmeter         | elevation                 | Relative Höhe/Höhenunterschied/etc. |
| Höhenkorrektur     | elevation correction      |                                     |
| Formular           | form                      |                                     |

# General information
In the moment there are 4 functions which can be added to template etc.

| | |
|-----------------------|------------------------------------------------------|
| __($text)             | Returns the translation for a textstring             |
| _e($text)             | Echoes the translation for a textstring              |
| _n($msg1, $msg2, $n)  | Returns singular/plural translation for a textstring |
| _ne($msg1, $msg2, $n) |                                                      |
# Plugins and tools
Every plugin and tool needs it's own textdomain.
Just add the following line to initPlugin():
Language::addTextDomain('<textdomainname>', '<Directory to the Translationdir>');

# External information
[Pontikis.net](​http://www.pontikis.net/blog/php-javascript-internationalization-gettext-poedit)