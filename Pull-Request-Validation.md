# Pull Request Validation Procedure

Currently the Vega Strike project sticks to the Pristine Master branching strategy (see [#48-comment] for more details).
Due to that, we want to make sure that everything that enters the master passes proper validation first.

## PR merge requirements

- Local validation (as describe below).
- Pull Request approval at least by one core developer.
- Travis CI pass.

## Local validation

As part of the validation, the author of the changes should run the game and do the actions described below. Starting a new game, and completing these steps in this order should take around 10-15 minutes.

- From the Main Menu, view the Introduction and the Credits, and verify the Vega Strike version number(s) displayed on each.
- Basic flight.
- Docking to a planet.
- On planet actions:
    - Save the game.
    - Read news.
    - Buy/Sell some goods.
    - Buy/Sell a ship upgrade.
    - Accept a mission from the bulletin board.
    - Talk to someone in the bar.
- Primary and secondary weapon usage.
- Fight (you can fight with Oswald).
- SPEC flight.
- A jump to a different system.
- Docking to a non-planet location (mining base, etc).
- Buy a ship. (If necessary, edit a save file to give yourself enough credits to do so.)

## Areas of interest

While completing those steps, the tester should look for oddities, especially in the areas that he changed.
In general the following aspects should be looked at:
- Graphics (textures, light, geometry, etc)
- Audio (noise, volume, synchronisation, etc)
- Physics (momentum, gravity, collision, etc)

For any questions on the matter, feel free to ask questions on [Gitter].

[#48-comment]:https://github.com/vegastrike/Vega-Strike-Engine-Source/issues/48#issuecomment-610059003
[Gitter]:https://gitter.im/vegastrike/community
