# Building from source

Java 17.

```bash
./gradlew build                        # mod jar: build/libs/
./gradlew :workbench:jar               # Workbench: workbench/build/libs/
./gradlew runClient                    # dev client (put Simple Voice Chat in run/mods)
./gradlew runClient -Pselftest=true    # test world with every device, screenshots in run/screenshots
```

- Textures: `python3 tools/make_textures.py`
- Banner and device renders: `tools/make_banner.py`, `tools/render_models.py`
- Workbench screenshot: `java -jar workbench/build/libs/venuesound-workbench-*.jar --snapshot out.png`

Where things are: `block/MixerLayout.java` (every console control), `block/PortLayout.java`
(every socket), `audio/SignalEngine.java` (the signal chain, shared with the Workbench),
`client/` (renderers).

---

<sub>This page is copied from [`docs/guide`](https://github.com/TonyD365/venue-sound/tree/main/docs/guide) in the repository. To change it, edit the file there (a pull request is welcome); edits made only here would be overwritten by the next copy.</sub>
