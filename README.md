ENGLISH:
[FIX] UE 5.6 Android packaging crash with PICO OpenXR (and any plugin with xmlns:android in APL root tag) — "AndroidManifest.xml is invalid: xmlns:android is a duplicate attribute name"

Hey everyone. Posting this because I spent a long time on this problem and found zero working solutions online. Hopefully this saves someone else the same pain.

---

THE PROBLEM

I'm working on a VR passthrough project for PICO 4 in Unreal Engine 5.6. Every time I tried to package for Android, it crashed during manifest generation with this error:

ERROR: AndroidManifest.xml is invalid
System.Xml.XmlException: 'xmlns:android' is a duplicate attribute name.

The crash happens inside UEDeployAndroid.cs, in the GenerateManifest method, at the XDocument.Parse() call.

---

ROOT CAUSE

This is a UE 5.6 engine bug, not a PICO plugin bug. Both old and new versions of the PICO SDK have xmlns:android on their APL <root> tag. In UE 5.6, the engine changed how it processes ExtraManifestNodeTags — it now writes those APL root tag attributes directly into the manifest text string. Since the engine already writes xmlns:android itself (via ManifestXMLNamespaces), you end up with it declared twice in the raw string, which makes XDocument.Parse() throw immediately.

---

THINGS I TRIED THAT DIDN'T WORK

1. Removed xmlns:android from PICO's APL <root> tag — The .NET XML parser then threw 'android' is an undeclared prefix because it needs the declaration present when parsing the APL file itself.

2. Added <removeAttribute tag="manifest" name="xmlns:android"/> inside <androidManifestUpdates> — UPL doesn't support removing namespace declarations at that stage, so the duplicate still appeared.

3. Upgraded to PICO SDK 3.3.0 — Same xmlns:android on <root>, same crash.

4. Previous attempts at fixing UEDeployAndroid.cs — I tried removing duplicate XAttribute objects from XDoc.Root after ProcessPluginNode. This doesn't work because .NET's XDocument doesn't store namespace declarations as regular XAttribute objects — they're tracked internally, so iterating and removing them has no effect on the serialized output. I also tried a post-XDoc.ToString() regex strip, but the crash happens before that, at XDocument.Parse().

---

THE ACTUAL FIX

The duplicate is already present in the raw text string before XDocument.Parse() is called. The fix is to filter ExtraManifestNodeTags at the point where they're written to the manifest text — skip any xmlns:prefix= declaration whose prefix is already declared in ManifestXMLNamespaces (which covers android, dist, and tools).

In UEDeployAndroid.cs, find this block (around line 2871):

if (ExtraManifestNodeTags != null)
{
    foreach (string Line in ExtraManifestNodeTags)
    {
        Text.AppendLine("          " + Line);
    }
}

Replace it with:

if (ExtraManifestNodeTags != null)
{
    HashSet<string> DeclaredXmlnsPrefixes = new HashSet<string>(
        ManifestXMLNamespaces.Select(ns => ns.Alias),
        StringComparer.Ordinal);

    foreach (string Line in ExtraManifestNodeTags)
    {
        string Trimmed = Line.Trim();
        System.Text.RegularExpressions.Match XmlnsMatch =
            System.Text.RegularExpressions.Regex.Match(
                Trimmed, @"^xmlns:([a-zA-Z_][\w\-.]*)\\s*=");
        if (XmlnsMatch.Success &&
            DeclaredXmlnsPrefixes.Contains(XmlnsMatch.Groups[1].Value))
        {
            continue;
        }
        Text.AppendLine("          " + Line);
    }
}

The patched UEDeployAndroid.cs file is available here:
https://github.com/sdqsz/UnrealEngine5.6AndroidFix

---

HOW TO REBUILD UBT AFTER EDITING THE FILE

There are TWO copies of UnrealBuildTool.dll and UAT loads a different one than you'd expect. If you only copy to one location, the old DLL keeps running and nothing changes — this is the part that tripped me up the most.

Step 1 — Replace the source file:
Copy your edited UEDeployAndroid.cs to:
C:\Epic Games\unreal\UE_5.6\Engine\Source\Programs\UnrealBuildTool\Platform\Android\UEDeployAndroid.cs

Step 2 — Build:
cd "C:\Epic Games\unreal\UE_5.6\Engine\Source\Programs\UnrealBuildTool"
"C:\Epic Games\unreal\UE_5.6\Engine\Binaries\ThirdParty\DotNet\8.0.300\win-x64\dotnet.exe" build UnrealBuildTool.csproj -c Development

Step 3 — Copy to BOTH DLL locations:
copy "...\UnrealBuildTool\bin\Development\UnrealBuildTool.dll" "...\Binaries\DotNET\UnrealBuildTool\UnrealBuildTool.dll"
copy "...\Binaries\DotNET\UnrealBuildTool\UnrealBuildTool.dll" "...\Binaries\DotNET\AutomationTool\UnrealBuildTool.dll"

The second path (DotNET\AutomationTool\) is the one UAT actually loads when you package from the editor. This is not obvious and cost me a lot of time.

Step 4: Repackage from the editor.

---

Affected: UE 5.6 + any Android plugin whose APL file has xmlns:android (or xmlns:dist, xmlns:tools) on the <root> tag. PICO OpenXR SDK is the most common trigger but this applies to any such plugin.
Not affected: UE 5.5 and earlier — this is a 5.6 regression.

Hope this helps someone.


RUSSIAN: 
[ФИКС] Краш при паковке на Android в UE 5.6 с PICO OpenXR (и любым плагином с xmlns:android в root-теге APL) — "AndroidManifest.xml is invalid: xmlns:android is a duplicate attribute name"

Всем привет. Публикую это потому что потратил много времени на проблему и не нашёл ни одного рабочего решения в интернете. Надеюсь, кому-то это сэкономит время.

---

ПРОБЛЕМА

Делаю VR-проект с passthrough для PICO 4 на Unreal Engine 5.6. При каждой попытке запаковать под Android падало на этапе генерации манифеста с ошибкой:

ERROR: AndroidManifest.xml is invalid
System.Xml.XmlException: 'xmlns:android' is a duplicate attribute name.

Краш происходит внутри UEDeployAndroid.cs, в методе GenerateManifest, на вызове XDocument.Parse().

---

ПРИЧИНА

Это баг движка UE 5.6, а не плагина PICO. И старая, и новая версии PICO SDK содержат xmlns:android в теге <root> APL-файла. В UE 5.6 изменилась логика обработки ExtraManifestNodeTags — теперь атрибуты из root-тега APL-файлов записываются напрямую в текстовую строку манифеста. Поскольку движок уже сам добавляет xmlns:android через ManifestXMLNamespaces, в итоге это объявление оказывается в строке дважды — и XDocument.Parse() падает сразу.

---

ЧТО ПРОБОВАЛ — НЕ ПОМОГЛО

1. Удалил xmlns:android из <root>-тега PICO APL — парсер .NET XML тогда выдавал 'android' is an undeclared prefix, потому что объявление нужно самому APL-файлу при парсинге.

2. Добавил <removeAttribute tag="manifest" name="xmlns:android"/> внутрь <androidManifestUpdates> — UPL не поддерживает удаление namespace-деклараций на этом этапе, дубликат всё равно оставался.

3. Обновил плагин PICO до SDK 3.3.0 — тот же xmlns:android в <root>, тот же краш.

4. Предыдущие попытки пофиксить UEDeployAndroid.cs — пробовал убирать дублирующиеся XAttribute из XDoc.Root после ProcessPluginNode. Не работает: XDocument в .NET не хранит namespace-декларации как обычные XAttribute, они отслеживаются внутренне, поэтому итерирование и удаление не влияет на сериализованный вывод. Также пробовал regex-замену в строке после XDoc.ToString(), но краш происходит до этого — на XDocument.Parse().

---

НАСТОЯЩИЙ ФИКС

Дубликат уже присутствует в сырой текстовой строке до вызова XDocument.Parse(). Решение — фильтровать ExtraManifestNodeTags в момент записи в текст манифеста: пропускать любое объявление xmlns:prefix=, чей префикс уже задекларирован в ManifestXMLNamespaces (это android, dist и tools).

В UEDeployAndroid.cs найдите этот блок (примерно строка 2871):

if (ExtraManifestNodeTags != null)
{
    foreach (string Line in ExtraManifestNodeTags)
    {
        Text.AppendLine("          " + Line);
    }
}

Замените на:

if (ExtraManifestNodeTags != null)
{
    HashSet<string> DeclaredXmlnsPrefixes = new HashSet<string>(
        ManifestXMLNamespaces.Select(ns => ns.Alias),
        StringComparer.Ordinal);

    foreach (string Line in ExtraManifestNodeTags)
    {
        string Trimmed = Line.Trim();
        System.Text.RegularExpressions.Match XmlnsMatch =
            System.Text.RegularExpressions.Regex.Match(
                Trimmed, @"^xmlns:([a-zA-Z_][\w\-.]*)\\s*=");
        if (XmlnsMatch.Success &&
            DeclaredXmlnsPrefixes.Contains(XmlnsMatch.Groups[1].Value))
        {
            continue;
        }
        Text.AppendLine("          " + Line);
    }
}

Готовый пропатченный файл UEDeployAndroid.cs лежит здесь:
https://github.com/sdqsz/UnrealEngine5.6AndroidFix

---

КАК ПЕРЕСОБРАТЬ UBT ПОСЛЕ РЕДАКТИРОВАНИЯ ФАЙЛА

Существуют ДВА файла UnrealBuildTool.dll, и UAT загружает не тот, который вы ожидаете. Если скопировать только в одно место — старая DLL продолжит работать и ничего не изменится. Именно на этом я потерял больше всего времени.

Шаг 1 — замените исходник:
Скопируйте отредактированный UEDeployAndroid.cs в:
C:\Epic Games\unreal\UE_5.6\Engine\Source\Programs\UnrealBuildTool\Platform\Android\UEDeployAndroid.cs

Шаг 2 — соберите:
cd "C:\Epic Games\unreal\UE_5.6\Engine\Source\Programs\UnrealBuildTool"
"C:\Epic Games\unreal\UE_5.6\Engine\Binaries\ThirdParty\DotNet\8.0.300\win-x64\dotnet.exe" build UnrealBuildTool.csproj -c Development

Шаг 3 — скопируйте DLL в ОБА места:
copy "...\UnrealBuildTool\bin\Development\UnrealBuildTool.dll" "...\Binaries\DotNET\UnrealBuildTool\UnrealBuildTool.dll"
copy "...\Binaries\DotNET\UnrealBuildTool\UnrealBuildTool.dll" "...\Binaries\DotNET\AutomationTool\UnrealBuildTool.dll"

Второй путь (DotNET\AutomationTool\) — именно тот, из которого UAT загружает DLL при паковке из редактора. Это неочевидно и стоило мне кучи времени.

Шаг 4: Запускаете паковку из редактора.

---

Кого затрагивает: UE 5.6 + любой Android-плагин, чей APL-файл содержит xmlns:android (или xmlns:dist, xmlns:tools) в теге <root>. Самый частый источник — PICO OpenXR SDK, но проблема касается любого такого плагина.
Кого не затрагивает: UE 5.5 и ниже — это регрессия, появившаяся в 5.6.

Надеюсь, кому-то поможет.
