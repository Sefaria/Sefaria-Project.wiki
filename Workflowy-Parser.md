###### A script for parsing an Index (table of contents), a Version (text), and shared terms from Workflowy. Using `Parse_Index_and_Version.py` is a four step process:

### 1. Preparing the Workflowy Index:

Worklfowy stores nodes in outline form. The parser will utilize this form to create a layered table of contents.

Each bullet/node in the Workflowy outline should store a string of English and Hebrew text representing a single title in the Sefaria Database with the following parameters:
- Commas [,] - separate Hebrew from English titles.
- Forward slashes [/] - separate multiple alternate titles. 
- Text inside parenthesis [()] is ignored in the final table of contents. This is a good place to store notes related to particular sections.

For example: `Chatzi Kadish/Half Kaddish/Kaddish Le'ela/Reader's Kaddish, חצי קדיש/קדיש לעלא (remember to include transliterated text)` has a primary English title - Chatzi Kadish, primary Hebrew title - חצי קדיש, three alternate English titles and one alternate Hebrew title. It also has a note that will not appear in the table of contents.

### 2. Preparing the Workflowy version/text (optional)
In some cases, entering the version text into the Workflowy, rather than later through the Sefaria GUI might be preferred. If so, text can be added to outline nodes using the Workflowy "add note" feature. Simply hover the cursor over the appropriate bullet and select "add note". 

A few standards are used by this script when parsing:
- Text inside parenthesis [()] - is italicized (\<em>).
- A paragraph break [ie: the enter key] separates paragraphs.
- Forward slashes [/] are interpreted as line breaks.

### 3. Exporting the Workflowy:

To export, simply hover the cursor over the bullet of a root node in the Workflowy. Select "export" and choose opml. Save to opml file.

### 4. Running the Script

The parsing script is called `Parse_Index_and_Version.py`. 
It is located in `Sefara-Project/scripts/workflowy`

The script is set to post to the dev server by default. For now, the code must be changed to alter this behavior. 

The script requires the name of the opml export file from Workflowy as its primary argument. Two flags (in either order) are optional:
- -t stores all titles/nodes in opml as shared terms (not including root). Useful in some rare instances  including Sefaria's Siddur.
- -v saves text stored in opml in the form of Workflowy notes to a version of the text. <b> see step 2 </b>

So, for example, running the script might look like this: 

`python Parse_Index_and_Version.py ashkenaz.opml -v -t`


### 5. Example
![Workflowy Example](http://i.imgur.com/5dIBpT5.png)

  <outline text="Keriat Hatorah, קריאת התורה" >
            <outline text="Removing The Torah From Ark, הוצאת ספר תורה" >
              <outline text="El erech apayim, אל ארך אפים" _note="(אלו ימים שאין אומרים בהם &quot;אל ארך אפים&quot;: ראש חודש, חנוכה ופורים קטן וגדול ב' ימים, ערב פסח, תשעה באב ולא בבית האבל:)&#10;אֵל אֶרֶךְ אַפַּיִם וְרַב חֶסֶד וֶאֱמֶת. אַל בְּאַפְּךָ תוכִיחֵנוּ. חוּסָה ה' עַל יִשרָאֵל עַמֶּךָ וְהושִׁיעֵנוּ מִכָּל רָע. חָטָאנוּ לְךָ אָדון. סְלַח נָא כְּרוב רַחֲמֶיךָ אֵל:" />
              <outline text="Vayhi Binsoa, ויהי בנסע" _note="וַיְהִי בִּנְסעַ הָאָרן וַיּאמֶר משֶׁה קוּמָה ה' וְיָפֻצוּ איְבֶיךָ וְיָנֻסוּ מְשנְאֶיךָ מִפָּנֶיךָ: /כִּי מִצִּיּון תֵּצֵא תורָה וּדְבַר ה' מִירוּשָׁלָיִם: /בָּרוּךְ שֶׁנָּתַן תּורָה לְעַמּו יִשרָאֵל בִּקְדֻשָּׁתו: " />
              <outline text="Brich Shmei, בריך שמה  (Zohar 369a/זוהר טסט:א)" _note="בְּרִיךְ שְׁמֵהּ דְּמָרֵא עָלְמָא. בְּרִיךְ כִּתְרָךְ וְאַתְרָךְ. יְהֵא רְעוּתָךְ עִם עַמָּךְ יִשרָאֵל לְעָלַם. וּפֻרְקַן יְמִינָךְ אַחֲזֵי לְעַמָּךְ בְּבֵית מַקְדְּשָׁךְ. וּלְאַמְטויֵי לָנָא מִטּוּב נְהורָךְ וּלְקַבֵּל צְלותָנָא בְּרַחֲמִין. יְהֵא רַעֲוָא קֳדָמָךְ דְּתורִיךְ לָן חַיִּין בְּטִיבוּ. וְלֶהֱוֵי אֲנָא פְקִידָא בְּגו צַדִּיקַיָּא. לְמִרְחַם עָלַי וּלְמִנְטַר יָתִי וְיַת כָּל דִּי לִי וְדִי לְעַמָּךְ יִשרָאֵל. אַנְתְּ הוּא זָן לְכלָּא וּמְפַרְנֵס לְכלָּא. אַנְתְּ הוּא שַׁלִּיט עַל כּלָּא. אַנְתְּ הוּא דְשַׁלִּיט עַל מַלְכַיָּא. וּמַלְכוּתָא דִּילָךְ הִיא. אֲנָא עַבְדָּא דְקֻדְשָׁא בְּרִיךְ הוּא דְּסָגִידְנָא קַמֵּהּ וּמִקַּמֵּי דִּיקַר אורַיְתֵהּ בְּכָל עִדָּן וְעִדָּן. לָא עַל אֱנָשׁ רָחִיצְנָא וְלָא עַל בַּר אֱלָהִין סָמִיכְנָא. אֶלָּא בֶּאֱלָהָא דִשְׁמַיָּא. דְּהוּא אֱלָהָא קְשׁוט וְאורַיְתֵהּ קְשׁוט וּנְבִיאוהִי קְשׁוט. וּמַסְגֵּא לְמֶעְבַּד טַבְוָן וּקְשׁוט. בֵּהּ אֲנָא רָחִיץ. וְלִשְׁמֵהּ יַקִּירָא קַדִּישָׁא אֲנָא אֵמַר תֻּשְׁבְּחָן. יְהֵא רַעֲוָא קֳדָמָךְ דְּתִפְתַּח לִבָּאִי בְּאורַיְתָא. וְתַשְׁלִים מִשְׁאֲלִין דְּלִבָּאי וְלִבָּא דְכָל עַמָּךְ יִשרָאֵל. לְטַב וּלְחַיִּין וְלִשְׁלָם: " />
              <outline text="L'kha Hashem, לך ה" _note="(חזן:) גַּדְּלוּ לה' אִתִּי וּנְרומְמָה שְׁמו יַחְדָּו: &#10;(קהל:) לְךָ ה' הַגְּדֻלָּה וְהַגְּבוּרָה וְהַתִּפְאֶרֶת וְהַנֵּצַח וְהַהוד כִּי כל בַּשָּׁמַיִם וּבָאָרֶץ: לְךָ ה' הַמַּמְלָכָה וְהַמִּתְנַשּא לְכל לְראשׁ: רומְמוּ ה' אֱלהֵינוּ וְהִשְׁתַּחֲווּ לַהֲדם רַגְלָיו קָדושׁ הוּא: רומְמוּ ה' אֱלהֵינוּ וְהִשְׁתַּחֲווּ לְהַר קָדְשׁו כִּי קָדושׁ ה' אֱלהֵינוּ: " />
              <outline text="Av Harachamim, אב הרחמים" _note="אַב הָרַחֲמִים. הוּא יְרַחֵם עַם עֲמוּסִים וְיִזְכּור בְּרִית אֵיתָנִים. וְיַצִּיל נַפְשׁותֵינוּ מִן הַשָּׁעות הָרָעות. וְיִגְעַר בְּיֵצֶר הָרָע מִן הַנְּשוּאִים. וְיָחון אותָנוּ לִפְלֵיטַת עולָמִים. וִימַלֵּא מִשְׁאֲלותֵינוּ בְּמִדָּה טובָה יְשׁוּעָה וְרַחֲמִים:  " />
              <outline text="V'tigaleh v'teraeh, ותגלה ותראה" _note="וְתִגָּלֶה וְתֵרָאֶה מַלְכוּתו עָלֵינוּ בִּזְמַן קָרוב. וְיָחון פְּלֵטָתֵנוּ וּפְלֵטַת עַמּו בֵּית יִשרָאֵל לְחֵן וּלְחֶסֶד וּלְרַחֲמִים וּלְרָצון וְנאמַר אָמֵן. הַכּל הָבוּ גדֶל לֵאלהֵינוּ וּתְנוּ כָבוד לַתּורָה. כּהֵן קְרָב יַעֲמד [פלוני בן פלוני] הַכּהֵן. בָּרוּךְ שֶׁנָּתַן תּורָה לְעַמּו יִשרָאֵל בִּקְדֻשָּׁתו:.&#10;:קהל:) וְאַתֶּם הַדְּבֵקִים בה' אֱלהֵיכֶם חַיִּים כֻּלְּכֶם הַיּום)  " /></outline>