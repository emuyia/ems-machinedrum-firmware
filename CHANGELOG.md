## 26C31 dev

### Changelog

#### CUSTOM MACHINES

- Fixed PARAM PAGE + COPY / PASTE / CLEAR on the SYNTHESIS page of a custom machine, which copied the pattern (or the page, with record on) instead of the parameters. PARAM PAGE + YES now also works there
- Fixed the bar beside LEV not being drawn on tracks with a custom machine
- Custom machines are now always started with the DSP's address registers in the state that MDS describes

#### MODULATION

- Removed the left over FUNC + YES + SPEED shortcut for MULT

#### KIT / PARAMETER EDITING

- Fixed a stock bug where CTR-8P loses its destinations when a track, a machine or an LFO is copied and pasted, or an LFO is cleared ([#1](https://github.com/emuyia/ems-machinedrum-firmware/issues/1))
- PARAM PAGE + YES now keeps to tracks and parameters that exist on a CTR-8P
- PARAM PAGE + CLEAR now returns MIDI, CTR-AL and CTR-8P machines to their default values

#### SONG MODE

- The Machinedrum's SONG mode can now also lead another Machinedrum in PATTERN mode, sending each row's pattern and offset. Set up the leading Machinedrum as for a Monomachine. On the other one, turn on TEMPO IN and CTRL IN, and turn off PRG CHANGE IN
- Fixed a Monomachine starting each new row one step early when it follows the Machinedrum's SONG mode
- Fixed one MIDI clock too many being sent when another row is chosen while a song plays with TEMPO OUT and CTRL OUT on, and the Machinedrum's MIDI notes getting lost after it

#### MIDI / GLOBAL

- Fixed notes of MIDI machines occasionally staying on after STOP

#### SYSTEM / DISPLAY

- Fixed the screenshot SysEx request

## 26C30 dev

**From this version on, only the Machinedrum MKII with +Drive is supported.** I do not have access to a MKI model, so I can't promise features will work on it.

### Changelog

#### MODULATION

- Replaced the LFO window with a new MODULATION panel (FUNC + PARAM PAGE). UP / DOWN switches between its LFO-1 and LFO-2 tabs
- Added a second LFO to every track, with its own shapes, destination and trigger mode
- Both LFOs can now also modulate the ECHO, REV, EQ and DYN parameters of MASTER FX. They follow track 16 in the TRK setting
- LFO-2 can also modulate the speed, depth and shape mix of LFO-1 (LFOS, LFOD and LFOM)
- Added OFF as an LFO destination. This is the default for new kits and cleared LFOs
- LEV now selects the speed multiplier (MULT), and 2x has been added
- stable?All eight controls of both LFOs and MULT can now be parameter-locked: hold one or more TRIGs and turn an encoder, or press it to add or remove the lock. Up to 256 of these locks can be stored per pattern, not counting LFO-1's speed, depth and mix, which could already be locked
- stable?Added CONTROL ALL (FUNC + encoder or LEV) for MULT, shapes, speed, depth and mix
- Added PARAM PAGE + COPY/PASTE/CLEAR to copy, paste, clear and undo a single LFO, including between the two tabs and between tracks. FUNC + COPY/PASTE/CLEAR in the panel now acts on the pattern instead
- Added a one-pixel mark beside every parameter that an LFO is assigned to
- RANDOM is now the last option in the shape lists. Existing kits keep their shapes

#### TRIG CONDITIONS

- Expanded trig conditions with all k:n ratios through 8:8, additional probabilities, PRE / !PR (whether the track's previous condition played) and NEI / !NE (the same for the track before it)
- Conditions can now affect trigs, parameter locks or both. Hold TRIG + TEMPO to change the target: no prefix is both, `T` is the trig only and `L` is the locks only. In TRACK SETUP, FUNC + LEFT / RIGHT does the same for TRACK CONDITION
- Conditions, including TRACK CONDITION, now also work on trigless locks
- TRIG + FUNC + CLEAR now sets a trig to 1:1 (always plays), even if the track has a TRACK CONDITION. Previously it returned the trig to the track's condition, which is now done by clicking LEV
- Trigs with a condition (or microtiming) now blink alongside parameter-locked trigs
- Fixed conditions being judged incorrectly on the first step after PLAY, for example !1S and L2 playing on the first loop

#### MICROTIMING

- TRIG + SCALE now also opens and closes the microtiming popup
- LEV now adjusts microtiming while the popup is open. Pushing LEV while turning is faster, and clicking it returns the trig to its inherited timing
- Holding LEFT / RIGHT now repeats, and single presses wrap between -7 and +7
- Several held trigs can be edited together
- Added a small 1px graphic to preview the microtiming of a held trig without opening the popup, and microtiming is now also shown in the SWING view
- NO closes the popup without having to release the trig

#### SEQUENCER / TRIG EDITING

- Added multi-trig actions. Hold several TRIGs to:
  - Edit parameter locks, conditions, condition targets and microtiming across the held selection
  - Copy a group of trigs with their spacing, or paste one copied trig to every held destination
  - Clear and undo locks (CLEAR) or conditions (FUNC + CLEAR) separately, with messages showing the affected trig count
- Pressing an encoder while holding TRIGs now adds or removes that parameter's lock
- Added track duration changes (SCALE + FUNC + LEFT / RIGHT in REC mode), halving or doubling trig spacing and track length without changing track speed. Locks, conditions and microtiming are carried along
  - Keep SCALE held to reverse duration edits and recover the original trigs; releasing SCALE commits the result
- Removing a trig that has parameter locks in EXTENDED mode now leaves a trigless lock step. Tap the step again to add the trig back, or hold it and press CLEAR to remove its locks
- Holding a trigless lock step now shows and edits its locks without adding a trig
- Parameter-page LEDs now indicate locks on held trigs - other pages containing locks blink
- The ACCENT view now blinks steps that contain trigs or locks, and the SLIDE view steps that contain locks, so they can be seen while editing
- Hits are now prepared ahead of time and played on a fixed schedule, so timing is much more even in busy patterns, on tracks with their own speed, and at high tempos. All tracks on a step start together
- Tempo, LEDs and STOP now hold up in very busy patterns at up to 300 BPM
- Fixed tracks with their own speed going silent when TRACK SPEED was changed during playback
- Fixed the first step of tracks with their own speed playing at the wrong time after WRAP AFTER and SONG row changes
- Fixed the last hits before a pattern or SONG row change being lost on tracks with their own speed or microtiming
- Fixed step 1 playing twice on tracks with their own speed when a pattern was loaded before pressing PLAY
- Fixed parameter slides occasionally running too fast and arriving early when a track has its own speed
- Fixed all tracks occasionally going silent when pasting over the playing pattern
- Fixed the sequencer not stopping fully when picking another pattern, loading a SONG or leaving SONG mode while paused, or when a SONG reaches END
- Fixed playback continuing with a wrong step after picking another pattern, SONG row or position while paused, including Song Position + Continue from a DAW
- Fixed fast LEV turns past the minimum in TRACK SETUP setting the track length to 64
- Fixed track PASTE putting copied microtiming on track 1 instead of the destination
- Fixed track CLEAR not being undoable once FUNC was released
- Fixed the wrong kit loading after clearing a pattern during LIVE RECORD
- Fixed PATTERN undo loading the wrong kit for kits 065-128
- Fixed held notes being left on when changing mode with a TRIG held
- Fixed the second note of MIDI machines after PLAY being cut off by the end of the first
- Fixed the moving step light skipping steps with parameter locks while recording, and TRIG keys whose own track was sounding
- Edits that cannot be made now show the actual reason, instead of always `MICROTIMING FULL`

#### KIT / PARAMETER EDITING

- Added a shortcut to open EDIT KIT directly (KIT + PARAM PAGE)
- Added a SETTINGS box to EDIT KIT, containing the selected track's output (OUTP), tuning (TUNE), MUTE and TRIG groups. The DEFAULT and TONAL tuning options are now called OFF and 24T. Output routing has moved here from FUNC + YES + VOL
- Refined the EDIT KIT layout, with more rows in both machine lists and the kit and track in the title
- Added reload of the current parameter page from the saved kit (PARAM PAGE + CLASSIC/EXTENDED). The track must still have the same machine
- Added PRE / POST filter routing for SRR on each track. Hold FUNC + YES and turn SRR left or right to change its position without changing the amount
- Fixed EDIT KIT PASTE and CLEAR undo leaving the track's LFO changed

#### SONG MODE

- Redesigned EDIT SONG with separate ROW, BPM and MUT fields, and the row's kit name, position and duration in the title
  - LEV edits the selected field, and Sound Selection moves between rows
  - OFS now reaches 510 and LEN 512 steps. FUNC + LEV moves in increments of 16
  - FUNC + LEFT returns to the ROW field
- Added PRG OUT, accessed with YES on the PAT field: up to four Program Changes per row, each with its own MIDI channel. Output 1 follows the pattern by default
- Added SONG row cloning (FUNC + RIGHT in EDIT SONG), which inserts a copy of the row with its own copies of the pattern and kit. Program Changes set in PRG OUT are given the next unused program number
- Added a shortcut to open EDIT SONG at the currently selected row (FUNC + KIT + PARAM PAGE)
- Added SONG navigation shortcuts:
  - PARAM PAGE + UP / DOWN moves to the previous or next row using the loaded pattern
  - PARAM PAGE, then FUNC + UP / DOWN, moves to the first row or END
  - PARAM PAGE in EDIT SONG selects the queued row, or otherwise the playing row
  - Outside EDIT SONG, FUNC + UP / DOWN moves four rows, and NO returns to the queued row, or otherwise the playing row
- Improved responsiveness of the SONG panels
- Fixed inserting an empty pattern, or swapping tracks in EDIT KIT, not updating saved SONGs. Only the loaded SONG was updated, and names or other row data of saved SONGs could be altered
- Fixed a tempo change of the previous SONG row being applied after pressing PLAY again
- PAGE LEDs now follow each row's offset and length

#### STOCK MACHINES

- Added an attack parameter, ATK, on the last encoder (H) of sixteen stock machines: GND-NS, TRX-XT, TRX-CB, TRX-CH, TRX-OH, TRX-CY, TRX-CL, TRX-XC, TRX-RS, EFM-CB, EFM-CY, P-I-BD, P-I-SD, P-I-MA, P-I-ML and P-I-RS
  - At 0 the machine sounds exactly as it did before
  - The length follows the tempo: 32 / 40 / 48 are a quarter, half and whole step, 64 is a beat, 96 is a bar, and the maximum is almost two bars
- FUNC + encoder no longer writes values into unnamed, unused parameters. Values left behind under what is now ATK are cleared once
- Fixed the tuning of TRX-CB and EFM-CY while TONAL tuning (now 24T) is active: TRX-CB played an octave below the displayed note with its two oscillators swapped, and one of EFM-CY's oscillators was four octaves too high
- Fixed a ringing sound being slightly out of tune with 24T, or an additional oscillator of GND-SN, GND-SW or GND-PU falling silent at the lowest note, between turning up a pitch parameter and the track's next trig
- VOL now starts at 64 on new machines, new kits and cleared ROUTING pages

#### MDX-DERIVED MACHINES

Credit to [MDX X.14](https://github.com/jmamma/MDX) for the following machines, which were left out of 26A09 beta and are now included in this firmware:

- NFX-EV (envelope and ring modulation), NFX-CO (compressor) and NFX-UC (two comb filters), which process the neighbouring tracks
- INP-CA and INP-CB, compressors for inputs A and B

#### CUSTOM MACHINES

- Added support for custom machines in the open [Machine Dump Standard](https://github.com/jmamma/MDS) (MDS 1.0 and 1.1) by jmamma. These are additional synthesis machines loaded over SysEx
- Custom machines are kept in 128 banks of 48 slots on the +Drive. Each snapshot remembers its own bank, as it does its sample bank
- Added GLOBAL > FILE > MDS MANAGER for the machines in a bank: RECV, SEND, RENAME, ERASE, INFO, COPY, PASTE and SNDALL
  - The BANK column selects which bank is shown, so any bank can be edited without loading it
- Added GLOBAL > FILE > +DRIVE > MDS BANKS for whole banks: LOAD, NEW, RENAME, CLEAR, COPY, PASTE, LOCK / UNLOCK and MEMORY. The NONE row above bank 001 unloads custom machines altogether
- MEMORY makes room for more or larger custom machines by switching off built-in machines, singly or by family: TRX, EFM, P-I, GND and NFX. The choice is stored with the bank
- Loading a bank, or changing MEMORY for the loaded bank, requires the sequencer to be stopped
- Custom machines are listed in EDIT KIT under their own categories, where they can be auditioned like any other machine, and machines that are switched off are hidden. Kits containing custom machines can still be sent to stock firmware over SysEx, where those tracks are empty
- While a bank is loaded, EDIT KIT shows how much of the available DSP time the kit uses. Custom machines that would no longer fit are marked, and refused with `DSP LIMIT`
- A machine sent to the Machinedrum outside the manager is stored in the slot named in its dump, in the loaded bank
- SYSEX SEND ALL also sends which stock machines the bank has switched off. The custom machines themselves are sent with SNDALL

#### MONOMACHINE LINK

- Added support for the Monomachine's BRIDGE rows. The Machinedrum prepares the patterns and kits of another snapshot in the background while playing, and changes over without a gap. Requires supported firmware on the Monomachine
  - The prepared patterns and kits replace those with the same numbers in the working memory, so save your work to a snapshot first. Samples and the loaded MDS bank are not changed
- The Machinedrum's own SONG mode can now lead a Monomachine in PATTERN mode, sending each row's pattern and offset. On the Machinedrum, turn on TEMPO OUT, CTRL OUT and PRG CHANGE OUT (or give output 1 in PRG OUT its own channel) and turn off TEMPO IN. On the Monomachine, set TEMPO SYNC to EXT and TRANSPORT to ACCEPT, and turn off incoming program changes
- Fixed rows being ignored, or starting on the wrong step or a step late, when following a Monomachine, including after PLAY, STOP, pausing, and selecting a row by hand
- The Machinedrum now joins a Monomachine SONG that is already running, from the next BRIDGE row or the next row selected by hand

#### MIDI / GLOBAL

- Added GLOBAL > SYNC > OUT DELAY, which moves outgoing MIDI clock, transport and trig notes earlier or later relative to the Machinedrum's own sound (-10 to +30 ms). Saved per GLOBAL
- Outgoing MIDI clock is now much steadier under load. Clock and trig notes are lined up with the sound by default
- Improved timing when following an external MIDI clock
- Added NOTE LOCKS in GLOBAL > CONTROL > BASE CHANNEL. During playback in EXTENDED mode, incoming MIDI notes can use the receiving track's parameter locks at its current sequencer step
- Fixed LEV continuing from its old value after a LEVEL change was received over MIDI
- Menu navigation now wraps from last to first option and vice versa (blocked when holding an arrow, turning quickly, or using FUNC)
- Refined the layout of the GLOBAL menus
- Removed the IGNORE MIDI and IGNORE BOTH options from GLOBAL > SYNC > PATTERN SETUP, as they do not apply to the Machinedrum. Existing settings behave as ALL TRKS and IGNORE MUTED respectively
- Fixed GLOBAL copy, paste, clear and undo not including the settings added by this firmware
- Fixed inputs A and B being audible at a random level without an INP machine or A+B LEVEL being set
- Fixed MIDI clock occasionally being sent before the Start message
- Fixed a device following the Machinedrum's MIDI clock occasionally ending up one clock ahead after pausing with PLAY
- Fixed MIDI data being lost while playing busy patterns
- Fixed a CC received while changing BASE CHANNEL being able to overwrite the kit
- Fixed changes to the GLOBAL in use not applying immediately when it is pasted, cleared or received over SysEx
- Fixed TRIG keys keeping their old MIDI settings after the GLOBAL or the track's machine is changed over SysEx
- Fixed PASTE on the GLOBAL menu's TURBO row overwriting another GLOBAL
- Fixed an impossible tempo, such as 0 in a received SONG, freezing the machine. Tempo is now kept within 30-300 BPM
- Fixed one press of an arrow key occasionally moving two steps

#### SAMPLES

- Added the 21 E12 sounds to SAMPLE MGR, between the UW samples and R1-R4. Each can be received, sent, renamed, auditioned or erased, as with UW samples
  - Replacements are stored with the sample bank, and E12 and UW samples share the same memory. Erasing an E12 sound silences it and frees its space for UW samples
  - SEND ALL and ERASE ALL now include the E12 sounds. Sample banks saved without E12 replacements still use the original sounds
- Fixed most hits becoming silent after a sample was uploaded from a computer with SAMPLE MGR closed
- Samples in a locked bank can now be downloaded to a computer, and uploads are refused with a clear error

#### STORAGE / SYSEX

- Fixed SYSEX SEND > PAT+KIT sending all 128 kits instead of only the kits used by the selected patterns
- Fixed SysEx dumps not being stored after SYSEX RECV > VERF had been used earlier
- Fixed extended data going to the wrong slot when a computer directs a dump to a different position (SysEx command `6B`)
- Fixed SysEx dump requests for a range of kits, patterns or GLOBALs returning cut-off messages
- Received kits containing an unknown machine number now get an empty machine in its place
- Fixed FACTORY RESET sometimes being able to overwrite snapshot 001
- Fixed FACTORY RESET not resetting custom data added by this firmware
- Fixed a snapshot slot that could not be read being shown as empty

#### SYSTEM / DISPLAY

- Added a hidden boot menu that can be opened without power cycling. With the sequencer stopped, hold FUNC + KIT + BANK GROUP + PARAM PAGE and press TEMPO
  - Includes TESTMODE, EMPTY RESET, FACTORY RESET, SOFT RESET, MIDI UPGRADE and SEND UPGRADE. YES asks for confirmation, and NO goes back
  - The same keys leave MIDI UPGRADE and SEND UPGRADE again. An upgrade that fails or is cancelled before the new firmware starts being written returns to the installed one
- Added a screenshot SysEx request: `F0 00 20 3C 02 00 54 F7` returns sixteen messages, each `F0 00 20 3C 02 00 54 01 <chunk> <74 packed bytes> F7`, with `<chunk>` from `00` through `0F`, using the Machinedrum's standard 7-bit SysEx encoding, decoding to 64 bytes. The decoded chunks can then be concatenated into a native LCD bitmap (a 128×64, 1-bit bitmap stored column-major, bottom-to-top, MSB-first)
- Firmware now uses LZMA compression to create more space
- Further optimisations to screen drawing, encoder response, RAM usage and sequencer processing. Fast encoder turns no longer lose steps
- The GLOBAL menu now shows the firmware version and build time
- The exception screen now shows the active task and additional diagnostic data
- Fixed the LEV number showing an outdated value after a window closes, or while the TEMPO window is open

#### UPDATING FROM 26A09

- Existing conditions are converted automatically on first startup and when loading an older snapshot. This runs in the background and can take up to 30 seconds:

| 26A09 | Now |
| --- | --- |
| L1 / L2 / L3 / L4 | 1:1 / 2:2 / 3:3 / 4:4 |
| !L2 / !L3 / !L4 | 1:2 / 1:3 / 1:4 |
| 1S / !1S | 1ST / !1S |
| P1 / P5 / P9 | 10% / 50% / 90% |
| P2 / P7 (20% / 70%) | 25% / 75% |
| xP1 / xP2 / xP5 / xP7 / xP9 | T10% / T25% / T50% / T75% / T90% |

- Output routing has moved from FUNC + YES + VOL to EDIT KIT > SETTINGS. Existing routing is kept
- FUNC + COPY/PASTE/CLEAR in the MODULATION panel now copies, pastes or clears the pattern. Use PARAM PAGE + COPY/PASTE/CLEAR for the LFO
- Existing kits keep their VOL values. Only new machines and kits start at 64
- Kits using TRX-CB or EFM-CY with TONAL tuning will sound different, as their pitch has been corrected
- Snapshots from earlier builds need to be loaded and saved once before a Monomachine can use them for a BRIDGE

## 26A09 beta

### Changelog

#### MDX-DERIVED FEATURES AND FIXES

Credit to [MDX](https://github.com/jmamma/MDX) (~X.14) for the following features and fixes, which are included in this firmware:

- New machines: TRX-S2, GND-SW and GND-PU, with improvements to GND-SN, including additional oscillators, relative tuning and UNISON
- Per-track DEFAULT and TONAL tuning
- New LFO shapes: REV-LINEAR, REV-EXP, SINE, NOTCH and STEP
- Trig preview
- SDS-receive UI lockup fix
- External MIDI-trigger phase/polarity fix
- SONG row-0 repeat fix for MIDI Start
- Incoming Note/CC processing and scheduling improvements
- Long-running CC freeze fix
- High-load MIDI byte retention
- External-clock timer re-arming safeguards
- Unsaved-workspace request/receive SysEx commands

#### MACHINES / TONAL

- Added note-name display for pitch related params while TONAL is active, including quarter-sharp and three-quarter-sharp symbols
- Added relative interval display for PTC2 / PTC3 / PTC4 on relevant machines: includes `Q` for quarter tones, and `OFF`
- Moved GND-NS DEC from parameter slot 1 to parameter slot 2 (encoder B) to match convention of other machines ([#4](https://github.com/emuyia/ems-machinedrum-firmware/discussions/4))
  - Existing values, parameter locks, LFO destinations and explicit CTR-8P destinations are migrated automatically on startup or snapshot load
  - Stock-format SysEx retains the original parameter layout, with automatic conversion during send and receive
- Rearranged EDIT KIT panel to accommodate TONAL, shortened the machine summary, and adjusted navigation and the TRIG / MUTE group display to fit the revised layout

#### LFO

- Added per-track LFO speed division: 1, 1/2, 1/4, 1/8, 1/16, 1/32, 1/64 and 1/128
- Hold FUNC + YES and turn SPEED in the LFO editor to change the division. The SPEED label shows the selected division

#### LEVEL DISPLAY

- Added a temporary numeric LEV display when turning or pressing LEV
- LEV is displayed persistently in SONG mode and follows the selected track

#### TRACK / PATTERN SETUP

- Replaced SCALE SETUP with TRACK SETUP while GRID RECORD or LIVE RECORD is active, and PTTRN SETUP when recording is off
- Added independent track lengths and track speeds of 1/8x, 1/4x, 1/2x in addition to the stock 3/4x, 1x, 3/2x and 2x
- Added WRAP AFTER to control when the pattern's tracks restart together. Options are 2–1024 steps, INF, GLOBAL, LONGEST and SHORTEST. INF allows tracks to continue looping independently
- Added CHAIN AFTER to control when a queued pattern change takes place. Options are 2–64 steps, GLOBAL, LONGEST and SHORTEST
- LONGEST / SHORTEST follows the track with the longest / shortest duration, taking both length and speed into account
- Added GLOBAL > SYNC > PATTERN SETUP, with separate WRAP AFTER and CHAIN AFTER defaults for patterns set to GLOBAL
- Added independent LONG/SHORT MODE settings for WRAP and CHAIN: ALL TRKS, IGNORE MUTED
- Added TRACK CONDITION to TRACK SETUP, setting the default trig condition for the selected track
- Added LEV-push acceleration and FUNC + LEV adjustment in 16-step increments for numeric WRAP / CHAIN values, including their GLOBAL defaults
- Pressing REC switches between PTTRN SETUP and TRACK SETUP
- Added setup-specific copy, paste, clear and undo:
  - FUNC + COPY/PASTE/CLEAR while PTTRN SETUP is open affects the PTTRN SETUP params
  - PAGE + COPY/PASTE/CLEAR while TRACK SETUP is open affects the selected track's TRACK SETUP params
  - PAGE + COPY/PASTE/CLEAR while PTTRN SETUP is open affects the TRACK SETUP params of all sixteen tracks
    - Copying a single TRACK SETUP and then pasting on PTTRN SETUP applies it to every track

#### TRIG CONDITIONS

- Added per-trig conditions. Hold a populated TRIG and turn LEV to select a condition; TRIG + click LEV or TRIG + FUNC + CLEAR to return it to the TRACK CONDITION default
- Added these condition values:
  - L1: every loop
  - L2 / L3 / L4: the last loop of each two-, three- or four-loop group
  - !L2 / !L3 / !L4: the first loop of each two-, three- or four-loop group
  - 1S: the first loop only
  - !1S: every loop after the first
  - P1 / P2 / P5 / P7 / P9: 10%, 20%, 50%, 70% or 90% probability
  - xP1 / xP2 / xP5 / xP7 / xP9: the same probabilities, but a failed condition still applies parameter locks and slides without retriggering the sound or sending a MIDI note
- Conditions that differ from TRACK CONDITION are shown in an inverted box (like a param lock). Changing the track default through the value of an existing explicit condition retains that condition for subsequent default changes
- Up to 64 explicit trig conditions can be stored per pattern

#### MICROTIMING

- Added per-trig microtiming. While recording is enabled, hold a TRIG and press LEFT or RIGHT to open its timing popup; subsequent presses move the trig earlier or later
- Timing ranges from -7 to +7 in increments of one eighth of the track's local step duration
- Press LEFT + RIGHT to reset a trig to inherited timing
- Inherited timing follows the original SWING setting. Explicit timing overrides SWING for that trig, including explicit zero for a straight, unswung trig.
  - Microtimed values that differ from SWING are shown in an inverted box, like a param lock
- Up to 64 explicit microtiming values can be stored per pattern

#### PATTERN MANAGEMENT

- Added shortcuts to copy, paste, clear and undo patterns other than the one currently loaded: BANK A-H + FUNC + TRIG + COPY/PASTE/CLEAR/UNDO
- Added a persistent `MANAGE BANK A` / `MANAGE BANK B` etc. message while BANK + FUNC is held
- Added closing of the temporary PATTERN bank window by pressing the same BANK button again in addition to stock EXIT/NO
- Added CLONE PATTERN (BANK + FUNC + YES), which copies the current pattern into the next adjacent pattern slot and saves a copy of the live kit into a destination kit slot. The adjacent pattern slot is then queued
  - The destination is the next numbered pattern, including bank boundaries and H16 → A01. An occupied destination pattern is replaced
  - Kit allocation prefers an empty kit, then an unassigned kit
- Added automatic naming of the cloned kit. A trailing number is incremented, preserving leading zeroes where possible. Otherwise, `2` is appended without a space: `TEST` → `TEST2`. If the name is full, its last character is replaced with `2`
- Added 'empty pattern insertion' (BANK + FUNC + LEFT / RIGHT). This moves the neighbouring occupied block towards an available gap to make room on that side of the current pattern, carrying complete pattern data and updating SONG references and pending pattern targets. It does not wrap past A01 or H16
- Sequencer-page COPY/PASTE/CLEAR/UNDO while SWING, SLIDE or ACCENT is open now affects only that trig type and uses the corresponding message, such as `COPY SLIDE PAGE` or `COPY SWING PAGE`

#### KIT / PARAMETER EDITING

- Added track swapping in EDIT KIT with FUNC + LEFT / RIGHT, including wrapping between tracks 1 and 16
  - Swaps the machine, parameters, LFO relationships, TONAL state, routing, trig/mute relationships and live mute state
  - Updates the corresponding tracks in every pattern using the kit, including locks, timing, conditions, microtiming and page history
  - Updates SONG mute masks referring to those patterns
  - This operation saves and reloads the kit
- Added copying, pasting and initialising the eight parameters on the current SYNTHESIS, EFFECTS or ROUTING page with the parameter PAGE button + COPY/PASTE/CLEAR
  - SYNTHESIS page pasting supports same machine or compatible ROM machines
- Added parameter PAGE + YES to randomise the current page's eight parameters, and parameter PAGE + NO to move each parameter independently by 4–8 steps up or down
- Added FUNC + COPY/PASTE/CLEAR in MASTER FX to copy, paste or initialise all 32 REV, ECHO, EQ and DYN parameters
- Added parameter PAGE + COPY/PASTE/CLEAR in MASTER FX to affect only the visible eight-parameter tab. Repeating the matching CLEAR or PASTE on the same kit and scope undoes it
- Added parameter PAGE + YES / NO randomise and small-change actions for the visible MASTER FX tab
- Added FUNC + NO backspace in name editors
- Added FUNC + CLEAR to clear the whole name in name editors

#### ROUTING / INPUT MONITORING

- Added per-track output routing. Hold FUNC + YES and turn VOL on the ROUTING page to select GLOBAL, MAIN, or individual output A–F
- The VOL label shows the routing selection
- GLOBAL follows the selected GLOBAL's output map
- Added GLOBAL > ROUTING > INPUT menu, containing A+B LEVEL for direct monitoring of input A/B through output A/B without assigning an INP machine

#### MONOMACHINE SONG LINK

- Added synchronised external SONG following from a Monomachine running supported firmware
- A single checked SysEx command carries the destination pattern, row position and target MIDI-clock boundary, allowing pattern and offset changes to apply together during playback or on Start / stopped Continue
  - The MD must stay in PATTERN mode and follow the Monomachine's clock and transport
  - Make sure to set the MD's PRG CHANGE IN to OFF so ordinary Program Changes do not compete with the song-link command

#### STORAGE / SYSEX

- Increased kit capacity from 64 to 128
- Reduced song capacity from 32 to 12 to provide storage for the additional kits and extended pattern data. **Back up or move songs from those slots before installing.** Existing snapshots on +Drive are not rewritten until saved
- Added additional SysEx messages for all custom data backups. Stock data retains original versioning.
  - SYSEX SEND, SYSEX RECV and direct SysEx dump requests all support extended data messages
  - Loading stock messages reset absent custom fields to their defaults

#### UW SAMPLE TRANSFERS

- Added lossless compressed sample backups through SAMPLE MGR > SEND and SEND ALL
- Added GLOBAL > FILE > +DRIVE SETTINGS > COMPRESS UW SEND. ON sends compressed backups; OFF sends ordinary SDS
- SAMPLE MGR > RECV accepts both compressed backups and normal SDS regardless of the send setting
- Added an overall SEND ALL progress bar alongside the current-sample progress display

#### SYSTEM / DISPLAY

- Replaced the animated startup splash with a static display and project date/channel versioning
- Added an exception screen showing device/build identity, current pattern and kit, sequencer state, exception details, program counter, stack pointer and CPU registers
