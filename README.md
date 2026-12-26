<img align="right" width="64" height="64" alt="" src="src/main/resources/assets/litematicahub/icon.png">

# Litematica Online Hub

Find a build without leaving Minecraft. This client-side Fabric add-on puts the Hub's schematic catalogue in Litematica, so you can preview a build and save it straight to your schematics folder.

**[Download the mod](https://litematica-online-hub.shop/mod)** · [Browse the catalogue](https://litematica-online-hub.shop/?catalog) · [Report an issue](https://github.com/PonosDinozavr/litematica-online-hub/issues)

<details>
<summary>Коротко по-русски: установка и первая схема</summary>

1. На [странице загрузки](https://litematica-online-hub.shop/mod) выбери сборку **под свою версию Minecraft**. Установи её в папку `mods` клиентского профиля Fabric вместе с Fabric API, Litematica и MaLiLib. На сервер ставить мод не нужно.
2. Нажми **K** в игре или выбери **Онлайн-каталог** в меню Litematica. Клавишу можно поменять в настройках управления: **Открыть онлайн-галерею**.
3. Найди схему по названию или автору. Сузь поиск по тегу и версии игры, открой карточку и нажми **Скачать**. Затем загрузи файл через меню схем Litematica: сама загрузка не меняет блоки в мире.

Без подключения можно посмотреть последнюю сохранённую страницу каталога. Для скачивания новой схемы нужен интернет.
</details>

## Get your first schematic

1. **Install on the client.** Choose the Hub build for your exact Minecraft version on the [download page](https://litematica-online-hub.shop/mod). Put the JAR in your Fabric profile's `mods` folder alongside [Fabric API](https://modrinth.com/mod/fabric-api), [Litematica](https://modrinth.com/mod/litematica) and [MaLiLib](https://modrinth.com/mod/malilib), all for the same game version. No server mod is needed.
2. **Open the gallery.** Press **K** in-game, or choose **Online Gallery** in Litematica's menu. To pick a different key, look for **Open Online Gallery** in Minecraft's controls.
3. **Choose a build.** Search by title or author, filter by tag and Minecraft version, or sort by newest, downloads or likes. Open a card to read its description and flip through its covers when more than one is available.
4. **Download, then load.** Click **Download** to save the schematic to Litematica's schematics folder. Open it from Litematica to create a placement. Downloading alone does not place blocks in your world.

If the catalogue goes offline, you can still read the last cached page. A new download needs a connection.

## Compatibility

The Hub's download page lists **1.8.0 as a preview**, with a separate Fabric build for each game version. These are the minimum Java and Fabric API versions declared by those files; each also requires Fabric Loader **0.19.3+**.

| Minecraft | Java | Fabric API |
| --- | --- | --- |
| 1.21.11 | 21+ | 0.141.0+ |
| 26.1, 26.1.1, 26.1.2 | 25+ | 0.155.0+ |
| 26.2, 26.3 | 25+ | 0.156.0+ |

<details>
<summary>Source branches and build instructions</summary>

The source is organised by Minecraft version: [1.21.11](https://github.com/PonosDinozavr/litematica-online-hub/tree/1.21.11) · [26.1](https://github.com/PonosDinozavr/litematica-online-hub/tree/26.1) · [26.1.1](https://github.com/PonosDinozavr/litematica-online-hub/tree/26.1.1) · [26.1.2](https://github.com/PonosDinozavr/litematica-online-hub/tree/26.1.2) · [26.2](https://github.com/PonosDinozavr/litematica-online-hub/tree/26.2) · [26.3](https://github.com/PonosDinozavr/litematica-online-hub/tree/26.3).
Choose the branch for your target, for example:

```sh
git clone --branch 26.3 https://github.com/PonosDinozavr/litematica-online-hub.git
cd litematica-online-hub
```

Set `JAVA_HOME` to your JDK. Copy the Litematica and MaLiLib JARs named by `litematica_jar` and `malilib_jar` in that branch's `gradle.properties` into `libs/`. The checked-in Gradle configuration contains a machine-specific JDK path; override it for your own machine when building:

```sh
sh gradlew "-Dorg.gradle.java.home=$JAVA_HOME" build
```

Windows PowerShell:

```powershell
.\gradlew.bat "-Dorg.gradle.java.home=$env:JAVA_HOME" build
```

The built JAR is written to `build/libs/`.

</details>

[MIT license](LICENSE) · Copyright © 2026 ponos_dinozavr
