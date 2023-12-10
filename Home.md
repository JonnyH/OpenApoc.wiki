Big Functional Things I might want to look at in openapoc:

* Implement a deep copy for the GameState
  * Copy for async game saving?
  * If fast enough more funcional style update? state' = update(state); - or just subunits to allow easier threading?
* Move to std::format (or more likely libfmt)
* Rework all translation strings to make easier to translate (no more constructing strings like "I" << " did" << count > 1 ? "one " : "many " << " things", as each fragment is translated separately so often doesn't make sense stuck together again)
  * Possibly related to libfmt format changes, as that will likely change most translations anyway so makes sense to merge them. Also the libfmt format specifier allows indexed arguments, so can reorder in translations (e.g. format("The %s did %s to %s", actor, action, target) may likely need to re-order the replacements in the string depending on language)
* Overall i18n needs a complete rework - boost's support for POT allows poor layering, for mods adding new strings etc. Also need a way of selecting or showing available languages in launcher?
* Remove abuse of sp<>, most things aren't actually shared ownership it was just an "easy" way of avoiding having to think of lifetimes
  * Some sp<> go through the UI layer, to pin objects outside of the normal GameState lifetime, but they should probably be StateRef<>s, and handle a no-longer-valid reference, as the UI layer should drop those objects anyway. No point sending actions to a destroyed object.
* StateRefs<> could be a lot simpler - strings are expensive, prefixes are kinda useless as they're already typed
* Could see if a ECS could be a better fit? Composing types for the TileMap at least might be cleaner. How would this work with the TileMap locality lookups?
* Decouple GameState update and render loop - currently it being "owned" by the UI layer (CityView, BattleView) seems.... weird? And limiting to decouple gamestate update from UI update/render loop.
* Typed units - just vec3<int>/float for everything begs issues when we have multiple different units - having units for things like timescales instead of random "int"/"float"/whatever in some random scale seems odd (maybe investigate std::chrono?) Same with things like any vector in the tileview for position/direction/acceleration/whatever, can all be typed and overloaded operators corrected to return resultant types and conversions that are sane.
* Scalars too, like unit stats could all be typed instead of just "int" - then you know you take "damage" from "health" and not accuracy or whatever. Need to investigate if this is worth the churn and boilerplate though.
* All hotkeys should be abstracted and modify-able in settings
* Skirmish is a massive hack with half-assed faked up gamestate around it, it's amazing it even works at all. A better separation of the BattleState and overarching GameState may make this an easier fit? And then we can do it from outside a running game :)
* Does the OG game extraction stage need to be moved into runtime?
* Add debugging tools to GameState serializer - things like identifying unused xml nodes (likely shows a typo or similar), a minimal gamestate diff that works with object ordering?
* Super long term the above could be moved to a more usable tool?

System stuff:
* Macos launcher seems busted? Not actually running the executable in the .app?
* Fixup local scaling and things like mouse pointer position - then we could possibly handle hidpi better?
* What settings should be in the launcher? Frame rate and monitor stuff? Can that be detected?
