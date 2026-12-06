---
title: Dancing Mad (Ultimate) RDM Guide
card_header_image: /img/rdm-fight-tips.jpg
authors:
  - cyclopsdragon
  - argen
  - Balance-RDM-Staff
patch: "7.55"
lastmod: 2026-12-06T22:50:46.059Z
visibility: public
changelog:
  - date: 2026-12-06T22:56:08.632Z
    message: Created
---
# Introduction

Dancing Mad features DPS checks of varying difficulty, typically on the more lenient side for an on-content ultimate. Although the fight is uptime-heavy for an ultimate, it also features some non-standard burst windows where you won’t get 100% uptime due to phasing and damage thresholds. This means that the main damage variance you will tend to see is in p1 (due to some jobs having weaker openers, RDM included) and p4 (due to having two partial burst windows), with a bit of less-consequential variance in p3 due to varying degrees of cleave potential between different jobs.

There are five phases, with varying DPS checks and mechanical difficulties. These phases are commonly referred to by numbers, and will be referenced as below:

* Kefka: P1
* God Kefka: P2
* Exdeath and Chaos: P3
* Kefka Says: P4
* Ultima Kefka: P5

## Gearing and GCD Speed

This fight doesn’t really benefit from any particular GCD speed value, as most phase timings leave you with plenty of time to get your last hit in on the boss regardless of your GCD. Because of this, we recommend you use whichever 7.4–7.55 BiS set is most comfortable for you speed-wise.

## Addle and Magick Barrier Usage

You will want to match your mitigation usage to whichever mitigation plan is most commonly used in your region, whether this is Ikuya Mitty, LPDU’s mit plan, or something else entirely. This guide only calls out specific usages where the timing is tight.

## Embolden and Potion Usage

Embolden is used as soon as possible in the opener to fit a full use in at the end of P2, since P3 is the only phase with a variable kill time aside from the final phase. Buffs are then used off cooldown until the transition between P3 and P4, as well as the first buff usage of P5.

* P1: Opener, post-Gravity knockback
* P2: Forsaken, Trine
* P3: Between the Bowels of Agony debuffs, just before second Slap Happy
* P4: During the transition into the phase, during the resolution of Mana Release
* P5: At the end of Celestriad, after the final Forsaken stack

Potion usage in this fight is flexible due to the more lenient DPS checks. Generally speaking, you will want to use a potion in whichever phase you are trying to clear so that you can get to the next phase. When going for an actual clear attempt, however, potion timings tend to fall into the pattern below (with the first one being optional if your group has strong damage):

* P1: Second burst window
* P3: Any point before 8 seconds on the first BoA debuffs (with hold at the end of the phase to ensure the potion is available again for the p4 reopener) OR during the first buff window
* P4: Reopener triple combo OR double combo after the reopener
* P5: Forsaken triple combo

If you are trying to go for the earlier P3 potion timing but are finding that the group isn’t holding damage enough at the end of the phase for it to be back up in time for the P4 reopener, you can either move it a couple of weave windows earlier or go for the later potion timing. The timings are reasonably close in terms of damage, with the early potion line being a bit better when performed optimally and providing a bit more freedom in combo use during P4.

## Manafication Usage

Using Manafication off cooldown in this fight is highly impractical for two main reasons:

* A successful and strict Manafication rush in this fight requires a very late P3 killtime
* A successful Manafication rush will place the extra combo in P3, which is probably the most significantly-overkilled phase of the fight; it also can make P2 harder by slightly complicating early Forsaken movement

However, we do have a lot of flexibility in our Manafication usage in this fight, which we can direct towards two goals: gaining additional damage at the end of a phase to push past a phase boundary for prog, or smuggling an extra combo into a later phase for damage. Two examples: 

* You can use Manafication at the end of P3 to pump some extra damage into the end of the phase to push for a pull to reach P4, which is not typically how we would want to use Manafication in a clear pull due to P4 having arguably the strictest DPS check of the fight. 
* You can use Manafication at the end of P4 to push a pull to reach P5. Once you can reach P5 more comfortably, you can hold that use of Manafication for the downtime between P4 and P5, which can gain you an extra combo in P5.

## Vercure Usage

As with other fights in the game, Vercure can be used during downtime in-between phases to prepare an instant cast at the start of the following phase. This helps us get oGCDs off cooldown earlier and align our Dualcast window in a certain way for upcoming mechanics. However, unlike other ultimates, Dancing Mad has no downtime mechanics, so you won’t have to think as much about using Vercure for healing support or recovery during downtime. You will typically want to start off P2, P3, and P5 with a prepared Dualcast. 

## AoE for Mana Generation and Holding DPS

Due to the fixed killtimes in three of five phases in this fight, using AoE to continue generating mana while holding DPS is really only applicable at the end of P3. However, due to more lenient DPS checks, it can also be used at the end of P1 if you’re trying to take a particular line in P3 that involves spending two uses of Enchanted Reprise before P3 to set you mana up for both a triple combo to cleave both bosses during Bowels of Agony as well as a combo directly after Ultima Blaster to cleave both bosses before the second Decisive Battle cast finishes. This line will be discussed in detail later in the guide.

# Phase One: Kefka

The suggested opener for this fight makes use of prepull Acceleration to pull off a first GCD buff timing. It also holds Swiftcast in case you are assigned knockback tethers in Graven Image 1, since using Swiftcast in the opener would poorly align your GCD for this knockback. We actually don’t care about the Fleche drift incurred by this opener, because our Fleche would naturally be pushed back during Graven Image 3 and the transition into P2.

One important thing to note is that this opener doesn’t guarantee two procs after the combo. With that in mind, it’s actually beneficial to change the first proc cast into a Veraero/Verthunder III cast to gain the second proc, to give you slightly more damage in buffs. This should only be done if you don’t have both procs after the combo, as in that case, since we can avoid overwriting a proc, we should do so. The below sequence assumes having both procs available after the combo.

![](/img/red-mage-dancing-mad-ultimate-opener-1-.png)



Alternatively, if you can’t (or don’t want to) do a prepull Acceleration opener, you can use the following alternative. Keep in mind that this opener requires you to use a melee combo to handle the first confetti knockback and fix your Dualcast alignment.

![](/img/red-mage-dancing-mad-ultimate-no-prepull-acceleration-opener.png)

## Graven Image 1

The knockback tether will push you on the final instant cast GCD before the Swiftcast in the recommended opener, which gives you more than enough time to position for Mystery Magic. You can then Dualcast once to handle the Wave Cannon tower movement, and from this point forward you have a fair bit of freedom in how to use your movement resources. You will need some form of instant cast movement to handle the upcoming knockback, and you can either do a second Dualcast and then spend a charge of Acceleration (which should just be coming off cooldown after the prepull Acceleration opener), or you can elect to spend your odd minute melee combo here.

[Example of the opener and how to handle Graven Image 1 knockback](https://www.youtube.com/watch?v=-YEyC1T1d_g)

From this point forward, most of the mechanics in P1 can be handled simply by Dualcasting without even requiring the use of Sprint, as long as you keep your Dualcast on the same alignment that you arrive on after spending Swiftcast at the end of your opener. Because of this, we encourage you to find what combo usage is most comfortable for you in this phase, whether that’s using your combo for the first confetti knockback, holding it as late as possible for the start of Graven Image 2, or simply using this combo when you run out of procs to generate one. By the same token, you should also look for which mechanics you prefer to use Sprint for, and which uses of Sprint lock you out from using it again for other mechanics.

## Two-Minute Burst

The two-minute burst in this phase will begin just after the second confetti knockback. Typically, there are two main approaches: a 1e23 double combo or some kind of triple combo setup. 

* 1e23 double combo: For this, you can either play safe and use Manafication before the first combo, or try to get close enough after the knockback to initiate your first combo. If you use Manafication first, you should try to manipulate your mana levels to avoid overcap as much as possible; depending on the line you take later in the fight, a small amount of overcap doesn’t really matter here. 
* * The main advantage of this setup is that it saves a melee combo to simplify the movement in Graven Image 3.
* Triple combo: You can perform a slightly suboptimal 123 finisher Embolden sequence to enter the burst window, use an instant to set up a 123e entry into the burst window, or simply do a 1e23 entry into a triple combo. 
* * For the second (instant into 123e entry), you will either need to use your odd-minute combo before Graven Image 2, or use Enchanted Reprise to align the 123e.

## Graven Image 3

Dropping the arrows in this mechanic can be handled either with instants or with a Dualcast; it may appear to be a tight movement to get from your first arrow drop to the second and then plant there for a Dualcast, but you can either use Sprint to make the movement easier, or simply clip your GCD a small amount to ensure that you make it in time, since this will not stop you from getting your last GCD before the upcoming sleep/confusion. 

You can Dualcast through the knockback here, and as long as you are attentive to how far you need to move to your assigned position, you shouldn’t have any issues making it in time. However, if you do not have a Scholar and you are trying to Dualcast into your position, you will likely want to use Sprint here instead of the previously mentioned use if you want to Dualcast through here. 

If you only used two combos in the previous burst window (e.g. the first 1e23 double combo option), you can use one here after dropping your second arrow to make the movement far easier. This combo timing lands a Scorch before the downtime, giving you a free instant cast afterwards.

Once the short downtime is finished, you typically want your second and third casts to be instant. The second cast being instant allows you to weave Fleche and Contre Sixte, and the third cast being instant gives you plenty of time to look in the correct direction for the gaze mechanic.

To do this, you can set up an instant cast just before the downtime, either with Swiftcast, Acceleration, or a combo. It’s possible (but dependent on your ping) to get eight total GCDs before the end of the phase, but the eighth will ghost, meaning it’s only useful for mana generation. You can also hold over a use of Corps-a-Corps and Engagement from this phase to the next, or spend them here if you’re desperate to meet the check. If you aren’t desperate for damage, consider building a bit of extra mana with AoE here.

## Mitigation Tips

If your mitigation plan has you using Addle to cover both the first confetti knockback (Double-Trouble Trap) and the following Light of Judgement, this should align very nicely if you initiate a Dualcast or a melee combo following the laser damage, then use Addle after the Dualcast or the third melee hit.

# Phase Two: God Kefka



Prepare a Dualcast in the downtime before this phase; if you used Fleche in the last recommended spot, it will be available in the first weave window. From here, you have a couple of options. 

* Performing three more Dualcast pairs will align you perfectly to perform a triple combo, with the second combo aligning with either a 12e3 buff window or a 123e buff window, depending on your comfort with hitting the tighter 12e3 window. This triple combo is particularly great when you’re trying to prog p3, as it gives you a very solid p2 pot for damage. 
* If you’re taking the aforementioned line requiring two uses of Enchanted Reprise at some point before p3, you may elect to use them by the time you reach Forsaken, in which case you can start your combos at around the start of the buff window instead.

## Forsaken

Regardless of how you approach the burst window, you will be using a lot of movement resources during this mechanic. It may seem daunting to deal with the variance in movement between baiting Past’s End and Future’s End, and so holding some movement for those is helpful while you’re still progressing. However, once you become more comfortable with the mechanic, you will find that it’s possible to devise a movement plan that works regardless of which bait patterns and tower patterns you get. For example: 

* \-16 triple combo to begin the mechanic, weaving both Swiftcast and Acceleration after the first finisher of the third combo
* Spend Swift and Acceleration immediately, then Dualcast into Grand Impact and resume Dualcasting
* Use Acceleration after the 4th tower and spend one instant to reach the Past/Future bait, then Dualcast and spend the other instant to reach your position for the 5th tower
* Dualcast until the 6th tower, spend Swiftcast off cooldown, then combo again and Dualcast once more to cover the movement up to the 8th tower
* Acceleration or Dualcast to reach your final bait position

Furthermore, another possible advantage to taking the Enchanted Reprise line prior to p3 is that you can save uses of Reprise for Forsaken, making the movement even more lenient. Regardless of what you choose to do for this mechanic, keep in mind that you should be able to develop a movement plan that works every time.

## 6m burst and the double Enchanted Reprise line

When trying to clear this phase and get early prog of p3, you will want to double combo this burst window. This can manifest as either a 123e double combo or a 123 finisher Embolden double combo, depending on how much you delayed Embolden for the first burst window. However, once you are comfortable with the phase and clearing the damage check without issue, this is where the double Enchanted Reprise line becomes relevant. 

If you’ve spent two uses of Enchanted Reprise before the end of p2, you will have appropriate mana levels to only execute a single combo in this burst window off of Manafication, giving you an extra combo in p3 as well as four fully-cleaving melee combos throughout the phase. This is a massive boost to your p3 damage and can make the check very lenient. It is also possible if you simply overcap mana, but replacing two filler GCDs with Enchanted Reprise over the course of the first two phases gains 20–40 potency and gives you an additional GCD of movement to work with.

If you are doing a single combo burst at the end of the phase, you can either perform a 1e23 combo or soft clip Embolden before the first hit of the combo. Either is fine, as the boss stays targetable for a moment after the point where enrage would begin if the check isn’t made, so the small clip doesn’t actually lose you a GCD that matters. However, the soft clip burst is more viable the closer to off-cooldown you used Embolden in the prior burst.

Additionally, there is a lot of leniency on your use of Fleche and Contre Sixte throughout this phase; if you’ve been using them off cooldown up to this point, they will both come off cooldown with about 20 seconds left in the phase, and both will come off cooldown during the following downtime. Because of this, it’s advisable to hold both for the final buff window, unless you are the only buff job in your group.

## Mitigation Tips

Study your plan, and don’t underestimate the damage from the Forsaken cast. Having Magick Barrier for that cast is extremely helpful.



# Phase Three: Exdeath and Chaos

Prepare a Dualcast when you regain control, then focus on getting your oGCDs off cooldown, prioritizing Fleche and Contre Sixte in the first weave window. Both of your melee oGCDs will overcap during the downtime, so try to get them rolling ASAP as well. 

If you are entering this phase on the double Enchanted Reprise line: you will want to start a combo on either the second or third GCD of the phase, so plan your oGCD usage accordingly. If you’re going for an optimal earlier pot in this phase, you should come into this phase with a charge of Acceleration, start your combo after the prepared Dualcast, then press Acceleration after the first finisher. If you are not going for an optimal earlier pot, you can opt to press Acceleration when the bosses spawn and combo after two GCDs, or forgo bringing a charge of Acceleration into the phase to begin with. You will also want to spend Swiftcast if you are using a combo here to maintain oGCD alignment.

You can cleave the bosses as soon as Exdeath starts casting Thunder III, so holding your second Acceleration for this is advised. If you previously weaved Contre Sixte in the first weave window along with Fleche, it should become available as soon as the debuff falls off of you.

## Bowels of Agony Buff Window and Ultima Blaster

If you are doing the double Enchanted Reprise line: You should be able to get three fully cleaving melee combos at this burst window. Start a combo after the first crystals resolve, at about -7 on Embolden, resulting in Embolden landing after your first finisher. This is also the perfect timing for your potion if you’re trying to push as much damage into this phase as possible to see p4, and the ideal weave here actually has you weaving Embolden late in this weave window to catch the Enchanted Zwerchhau in the third melee combo. However, this delay is optional, because the damage we gain from cleaving here more than makes up for suboptimal buff alignment. With this combo timing, you will spend your final Resolution just before Chaos jumps, and can then use Swiftcast immediately to maintain Dualcast alignment.

If not doing the Enchanted Reprise line, you can aim for two cleaving combos during the burst window. You will want to do a standard 1e23 combo. This can align weirdly if you delayed Embolden too much in p2, so for this line, you will likely want to be stricter about your use of Embolden in p2, or go for a 12e3 burst instead. If you Dualcast twice after this double combo, you will arrive at the same moment on the timeline as the prior option reaches after spending Swiftcast.

Regardless of your choice, make sure you are targeting Chaos for your last few GCDs before the knockback if you have Headwind, or Exdeath if you have Tailwind, and save the charge of Corps-a-Corps that you get at the end of the buff window. After either of the above options, the knockback will hit you just before your next GCD is available. It is perfectly fine to slightly delay your next GCD here rather than pressing another instant, as you can take a somewhat tight line to get an extra set of cleaving finishers after Ultima Blaster, for which it’s advisable to wait a moment anyway. If you perform one Dualcast and then spend Acceleration, you may be able to do cleave damage with Grand Impact and the Acceleration-boosted Impact by targeting Exdeath if your tanks are keeping the bosses together.

After you reach your position and have weaved Fleche (six GCDs after the knockback), you can wait until you hear the fourth or fifth laser from Ultima Blaster’s final resolution, then press Corps-a-Corps and start a melee combo. This will clip your GCD slightly, but will reward you with an additional full set of cleaving combo finishers; if you delay your combo to the next GCD, there is a risk of Resolution not damaging Chaos due to the Fated Hero debuff applying. If you are doing the double Enchanted Reprise line, be careful to ensure that you have the appropriate 50|50 mana to execute this combo, as it can be a little bit tight and may require you to watch your levels to decide which spells to cast before the combo.

[Example of this full cleave sequence on the Reprise line, including potion timing to allow a reopener potion in p4](https://www.youtube.com/watch?v=s5yr-uRKb_I)

## Earthquake and Black Hole

Similarly to Forsaken, when progging this section of the fight, you may want to hold up extra movement to ensure you can execute the mechanic freely, but once comfortable, you should be able to use the same movement plan regardless of your assignment and strategy. 

Tether grabs and swaps will frequently align poorly with our current Dualcast alignment, so Acceleration will be a key tool to make these grabs more comfortable, especially if you are assigned First in Line in the DSA strategy. For example, as the First in Line DPS in this strategy — assuming you’ve kept Fleche off cooldown for the entire phase — you can weave Acceleration in the same window as Fleche while moving to grab your tether, spend Acceleration to ensure that you’ve grabbed your tether and moved it to the correct position, then hardcast while the first laser hits you. You then have two instants to grab and position the second tether.

[Example of First in Line movement under the DSA strategy](https://www.youtube.com/watch?v=av5PJB99na4)

Tethers after the second Slap Happy will easily be covered by a double combo buff window, and you can reserve a charge of Acceleration for after Exdeath’s final Thunder III tankbuster if you need to grab a tether after Kefka first jumps onto the arena. You can then use a combo, Swiftcast, and Acceleration to handle the Implosion into Slap Happy movement, ensuring that you have an instant available after Slap Happy resolves so that you don’t risk initiating a Dualcast as a black hole spawns on top of you.

## Stomp-a-Mole and holding DPS

In early prog, you have the option to expend a melee combo during Stomp-a-Mole to give yourself additional movement and damage. However, once comfortable with this phase, the damage check is fairly lenient, so you will likely find yourself holding damage here, even potentially forgoing casting entirely to ensure that Exdeath doesn’t die earlier than desired. It’s typical for groups to aim to kill Chaos first, since one boss needs to be dead before they start their enrage casts and the melees are targeting Chaos.

Once you are making the DPS check comfortably, you will want to save as much mana as possible for p4. Optionally, you can spend the first three hits of a melee combo before Exdeath dies, in order to enter p4 with finishers. The typical buff timing here is to use buffs as Exdeath is about to die, to allow for a longer window of buffs at the end of p4 where jobs with 1m burst are able to fit more of it into the phase while also fitting it into the start of the phase.

## Mitigation Tips

If your mitigation plan asks you to use Magick Barrier on the first set of BoA debuffs, you can queue it up to weave it after spending both Grand Impact and Acceleration during the first Thunder III cast. It will barely catch the debuffs (regardless of whether it’s fire or water first), and then will also cover the first hit of the following Thunder III tankbuster. However, it’s more important for this Barrier to cover the debuff resolution, so if you experience any issues with timing, simply weave it in the prior weave window.



# Phase Four: Kefka Says

There aren’t really any concerning movements in this phase, since all of the movements are quite short. Your Dualcast alignment generally doesn’t impact how easily you can do the movement in this phase. After spending a charge of Acceleration after your initial burst to avoid overcap (or to help with movement if you reopen with a double combo), Acceleration can be entirely reserved for resolving Stillness/Motion.

[Example of using Acceleration to resolve Stillness/Motion while using other resources to resolve gazes](https://www.youtube.com/watch?v=_GDxvXLMlx4)

However, if you’re tasked with Stillness and real gazes, DO NOT GREED. Greeding these mechanics is theoretically possible for us without losing uptime, but it is absolutely not necessary the vast majority of the time. Prioritize successfully resolving all of the mechanics and not taking any damage downs.

When first trying to clear this phase, aim to spend five or six combos (counting the one you begin before p4 if you are doing so), with any combos after the fourth needing to be spent well in advance of the second Embolden use. The enrage timer of this phase is deceptive if you are watching a clear video: Kefka will actually become untargetable about 10 seconds early if he is not pushed below 25% by that point, making the true enrage timer of this phase about 2:03.

Once you are comfortably making the check, if you are confident in your particular group’s damage for p4, you can stop spending combos after the fourth and reserve as many resources as possible for p5. This should not be treated as the desired line, but rather as an option that you can take if you are absolutely confident in your group’s damage. If there is any doubt whatsoever, you should spend more than four combos in this phase; it is better to reach p5 with fewer resources rather than having an avoidable enrage in p4. 

That being said, if you do enter p5 with held resources, you will likely have eight combos throughout the phase. On top of this, you can hold Manafication at the end of this phase and use it at a specific moment in the downtime to get an extra use in p5, resulting in nine combos total. However, if you are projecting a fast p5 kill, holding this use of Manafication can result in not completing your last combo of the phase before the boss dies.

## Mitigation Tips

Study your plan, and don’t miss your use of Magick Barrier! The start of this phase hits like a truck, so any leg up you can gain here is very important. Your healers will thank you!



# Phase Five: Ultima Kefka

If you carry over Manafication from the prior phase, you should aim to use it during the transition after his first text box disappears. This will result in it coming off cooldown at perfect (but slightly tight) timings throughout the phase, allowing you to double combo at the first burst window, and to triple combo + potion at the second burst window.

Until the Forsaken enrage sequence, most movements in this phase can be resolved with only Dualcast and a healthy dose of confidence. That means you will want to use Acceleration and your non-burst combos to relieve pressure from yourself in the places where you are least confident. Possible places to use Acceleration are Flood, both instances of Maddening Orchestra, Celestriad, and Stray Apocalypse.

Starting the phase with a prepared Dualcast and two melee combos will give you just enough movement to resolve Flood if you are on top of your movement. If you don’t have capped resources, you can instead spend one combo and use Swiftcast to reach the same alignment. You will also need to use Acceleration once around the time of Flood to avoid overcapping, but depending on proc RNG, you may be able to hold the resulting Grand Impact for Maddening Orchestra.

## Celestriad, buffs, and Stray Apocalypse

Performing a single combo + Swiftcast for Celestriad is helpful to make the start of the mechanic safer, particularly if you get no debuff and need to determine your rotation direction, but it’s not strictly necessary. If you entered with capped resources and want to do this combo, you will need to start it at the next available GCD once the cast bar begins to avoid overcapping. 

If you reserved a charge of Acceleration, you can use it going into the Dualcast following this combo to make your movement into the third tower more lenient. Regardless of whether you Dualcast or Acceleration into the third tower, buffs typically go out during or after those two GCDs, with the latest possible timing being one GCD later, and you will want to combo at this time. With this combo timing, Manafication will come off cooldown after the first three melee hits if you used it during downtime, and you need to hit it ASAP.

Although not necessary to resolve the mechanic, using a third combo after bursting here is theoretically possible if you entered the phase close to cap; if you end up slightly short on one type of mana due to picking the wrong spells during Celestriad, you can spend Swiftcast first to give yourself the mana you need. This third combo covers the Stray Apocalypse exaflares and the following Stray Entropy spreads. If not spending a third combo here, Acceleration can be used instead to assist with a lot of the movement. 

Strictly speaking, you don’t need to use any movement resources for resolving these exaflares. However, because this is arguably the most chokeable mechanic of the phase, using a third combo or Acceleration will remove a lot of pressure, and so is advisable if you are prone to nerves. As a ranged job, we can also make use of certain strategies, such as hugging the NW or NE wall, in order to make the movement even easier, which makes Dualcasting the exaflares even more reasonable.

## Forsaken

Assuming you’ve kept on the same Dualcast alignment throughout the phase, you should be able to handle the enrage sequence movement pretty comfortably. Dualcast movement is sufficient for the first and third stack movements, you can use Acceleration for the second stack movement, and you will want to initiate a melee combo as the fourth stack appears to both cover that movement and ensure that you get three more combos before enrage. Additionally, if you are tasked with using Addle on the second half of Forsaken, you can spend Acceleration, then Dualcast and spend Grand Impact to weave Addle at the appropriate time.

If you timed your Manafication usage at the first buff window of the phase as described above, it should come off cooldown just in time to clip it into the weave window after your first combo finishers, allowing you to cleanly execute two more combos before enrage regardless of which line you took for mana. If you were late on Manafication at the first buff window, you may be able to reach the required mana level for a second combo with one instant cast instead. Don’t forget your potion in this final burst, and good luck with your clear!

## Mitigation Tips

Addle usage in this phase can be quite tight if you are expected to Addle the second half of the Forsaken sequence. If using Addle on the second Ultima Repeater, you will ideally want to use it about one GCD after the third tower in Celestriad, meaning in either the first or second weave window of the melee combo you start after Celestriad. If you just want to catch the Ultima Repeater, you can use it after arriving in your final tower, but it’s better to use it in this tighter late window to cover both of the Fell Forces autos after Ultima Repeater.



# Clear PoVs

God Onokowo: <https://www.twitch.tv/videos/2842887398>

Hildegard Adler (3rd GCD buffs): <https://www.youtube.com/watch?v=r-kWG69XTNo>



#### Authors

Draid Kylian

Argen Yin

The Balance RDM Team