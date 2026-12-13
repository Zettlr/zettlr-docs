# A Note on Security

The Markdown format is in general a very safe way to write. Unlike Word documents which can only be safely opened in a restricted mode, Markdown documents can be viewed with much less caution.

Nevertheless, even Markdown documents can come with certain security implications. Such documents could contain malicious code that can put your safety at risk. Additionally, templates or other resources that you download from the internet could contain malicious code or even download viruses and malware onto your computer.

There is also the apps we use to view these documents. Even if the document format itself is safe, the same may not be true for the app. There may be small or bigger security issues that, when used by malicious actors, can be turned into attack vectors that put your data or your computer at risk.

On this page, we outline the various ways in which working with Zettlr could expose you to potential security issues if you are not careful. If you follow the general security guidance in this document and be vigilant, you should always be on the safe side.

> [!info]
> Zettlr is constantly vetted by security researchers who audit the app for any ways in which malicious actors could execute code where you would not expect it. If we receive notification of such a security-critical issue, we will rectify the issue as soon as possible, and inform you on our social media channels. Please make sure to follow Zettlr on [Mastodon](https://fosstodon.org/@zettlr) or [Bluesky](https://bsky.app/profile/zettlr.com), or join our [Discord](https://go.zettlr.com/discord). As a general rule: Always make sure to update the app to the latest available version. This is the easiest way to keep yourself safe.

## 1. Executive Summary: General Tips for Safety

Zettlr gives you large amounts of freedom when it comes to working with your Markdown files. Therefore, Zettlr's ability to execute arbitrary code while importing, viewing, and exporting Markdown documents is not a security flaw but a conscious design decision. If we prevented any arbitrary code from executing, working with Markdown and exporting your documents would constrain you unreasonably. To cite an old adage: “With great power comes great responsibility.”

That being said, we view security as a shared responsibility between the maintainers and users of the app. The job of the maintainers is to prevent malicious actors from exploiting weaknesses in the app to harm you in ways you cannot avoid – either because you cannot reasonably be expected to notice this, or because it does not require you to interact with some malicious document at all. The job of the users, on the other hand, is to exercise reasonable caution, especially when it comes to working with Markdown documents of external origin.

For our users, this means: try not to download Markdown documents from an external page, and, if you have to, ensure you first open it as a raw document – that is, without any of the renderers active. This also holds for documents you receive from coworkers, since they may have overlooked malicious contents.

Check every document for potential signs of unusual contents – odd links, weird images, or even HTML code such as iframes, which may use some weakness in Zettlr that we don't yet know about (a so-called "zero-day" vulnerability). Essentially, treat Markdown documents of unknown origin like your emails – instead of sending you spam, someone who wants to get your data may instead send you a Markdown document.

This extends to shared folders. Many of us use file sharing services such as OneDrive, Google Drive, Nextcloud, Dropbox, and the likes to either backup documents on the cloud, or to collaborate with others on documents. When other people have access to documents that are being synchronized onto our computers, there is a chance that malicious documents make it onto our computers without us actively downloading them.

Keep an eye out on folders that other people can modify – even your coworkers. They may inadvertently place malicious documents in there that the cloud sharing service then copies onto your computer. If you have a folder open as part of a trusted workspace in Zettlr, it will automatically scan new documents as they arrive and show them to you within the app. Always keep an eye out for unexpected files that show up in such shared folders – executable files (`.exe` on Windows, files without any filename extension on macOS or Linux), HTML files you don't expect, and the likes.

Finally, when you import or export documents with Zettlr, there are additional possibilities for harm. For both imports and exports, Zettlr uses Pandoc. Pandoc gives you a lot of freedom to style your exports and make them beautiful, but this also includes the possibility for further attempts at your data. Therefore, only import or export documents that you have thoroughly vetted using settings that you understand. Read the [Pandoc note on security](https://pandoc.org/MANUAL.html#a-note-on-security) for more information on imports and exports.

We recommend you always update Zettlr to the most recent version. Security issues will be fixed with new updates. We also keep Pandoc up to date with updates. As long as you install such updates as soon as possible, you will be as safe as possible.

In the sections below, we give you specific guidance on how to keep your data and computer safe even if there are vulnerabilities we have not yet discovered.

## 2. Cloud File-Sharing (OneDrive, Nextcloud, Google Drive, Dropbox, etc.)

An easy way for potential malicious actors to harm you and/or your computer can be cloud file-sharing services such as OneDrive, Nextcloud, Google Drive, Dropbox etc. When you open a folder in Zettlr that is synchronized via such a file-sharing cloud service, there is a potential risk for attacks to happen. Therefore, be careful which folders you open within Zettlr.

The app gives you a lot of freedom to construct documents with rich content, but this can also be an attack vector for malicious actors. They could, for example, share with you a Markdown document that includes a malicious iframe element that loads another document in this very folder that can execute malicious code. There are many potential ways to use such cloud file-sharing services to infiltrate your computer. By design, Zettlr trusts folders you import and many security vulnerability reports that we have received over the past years require this precise attack vector.

> [!tip]
> Only open files and folders from cloud file-sharing providers in Zettlr where the people that have access to this are people you trust. Even then, however, tread carefully, as they may unknowingly add malicious files there as well. Make sure you trust every individual file present on such shared folders.

## 3. Code Execution while Reading and Writing Markdown Documents

Markdown is a perfectly safe format because it consists only of source code. In other words, Markdown can be read as-is, just by taking notice of the various formatting characters contained in the document.

Sometimes, however, viewing plain Markdown text can become arduous. For example, when you proofread a text, you will want to read the descriptions of links, but not the actual links. Likewise, when you create a table, you oftentimes do not wish to see the many formatting characters but only the actual table contents.

Zettlr aims to make viewing and writing Markdown easier for you. For this, Zettlr needs to pre-render some elements in your documents. For example, pre-rendering images is very helpful. However, images can contain malicious code. A similar issue occurs with rendering tables in the Table Editor: each cell in the table could contain malicious HTML code that will be executed upon rendering it.

Therefore, many of the renderers that make Markdown readable can execute malicious code in documents and put your safety at risk.

If you only open files from sources you trust, this should not be an issue. However, if you frequently have to open Markdown documents from the internet or from sources you cannot fully trust, it may make sense to disable these renderers to ensure that no Markdown document with malicious code can harm you. Disabling these renderers will make your Markdown code a bit more difficult to read, but it will also prevent any malicious code from putting you in harm's way.

By disabling all renderers, Zettlr will not accidentally execute any unsafe code contained within Markdown files. You can quickly switch between Zettlr’s Preview mode and Zettlr’s raw mode using the status bar toggle. Otherwise, you can use the corresponding setting.

::: warning Pasting Text
When you paste some text into a document with active preview mode, Zettlr will immediately attempt to render this. If the text in your clipboard contains any harmful code, it would be immediately executed. So be vigilant when copying seemingly harmless text.
:::

A final note of caution: Zettlr also includes the ability to generate link previews when you hover over a link with your mouse. This can be handy to see where a link leads to, but if for whatever reason a link to a malicious website makes it into your documents, Zettlr would contact this malicious website to fetch information to present you in the link preview. You can disable link previews globally in the settings. Then, Zettlr will never contact any other website to fetch a link preview.

## 4. Markdown Documents Downloaded from the Internet

One infamous attack vector is to distribute Markdown documents with malicious code. Therefore, the best bet is to never download Markdown documents from the internet.

If you have to download a Markdown file and doubt its safety, we recommend opening it with a regular text editor beforehand (for example, Notepad on Windows, TextEdit on macOS, or any of the various available Linux-based text editors) and remove any raw HTML and other unusual code from the file before opening it in Zettlr. Also, check all elements for unusual text, links, etc.

If you activate the raw mode, it is also safe to open such a document directly in Zettlr instead. This way, you will get syntax highlighting, which will make documents easier to understand and check. Syntax highlighting on its own is unlikely to be an attack vector.

::: tip Rule of thumb
If a Markdown document contains almost exclusively HTML code, this should raise your suspicion. Markdown syntax is not of much use for malicious actors, so they will try to inject their code with HTML instead.
:::

## 5. Templates Downloaded from the Internet

Another attack vector is to distribute malicious templates. During exports, you can specify templates that will be used to typeset your Markdown documents. These can be HTML-files, LaTeX-files, or even Word documents. All of these files can contain malicious code.

It is likely that at some point you wish to download a template in order to customize your exports. However, because of the ability to insert malicious code into templates, this can be an easy way for attackers to compromise your computer.

Since templates are not written in Markdown, we recommend caution when you download templates from the internet. Unlike Markdown documents, which can be displayed safely, this is much harder with templates.

If you really want to download a template from the internet, **make sure to have someone you trust with technical expertise verify that the document is safe before you use it**!

::: tip Rule of thumb
Even if a colleague sends you a template, make sure to double-check it, since your colleague may have accidentally downloaded a harmful template and overlooked the malicious code.
:::

## 6. Code Execution During Import and Export

While you can prevent any code execution when reading and writing Markdown documents by disabling all renderers and switching to “raw” mode, it is impossible to prevent code execution during import and export. In order to properly import or export your files, Zettlr must allow code execution.

For example, if you include equations in your document and then export it to HTML, code is executed that will properly render these equations. Likewise, some templates may require code or resources from the internet to work properly.

Even if you do not download any additional templates, exporting and importing could still pose a security risk. Specifically, some of the standard templates that ship with Zettlr include online resources. While these are deemed safe, it could under some circumstances happen that malicious actors gain access to these online resources and inject harmful code.

This means that even when you export a Markdown document that you yourself created without any specific template, there is still a small chance that this could pose a security risk.

::: info Consult Pandoc's Security Information
Imports and exports are always facilitated with the help of Pandoc. Pandoc itself has collected a set of security recommendations that we implore you to read, understand, and follow to ensure you and your computer remain safe. [Read the Pandoc security note here](https://pandoc.org/MANUAL.html#a-note-on-security).
:::

## 7. Custom Export Commands

Zettlr allows you to specify arbitrary commands for exporting in the settings. This comes in handy when you, for example, use a pre-made Docker container that contains a specialized installation of Pandoc, or when you want to, e.g., upload the file somewhere. However, this means that you need to be able to trust whichever command you run. Never, under any circumstances, add or run a custom command in the settings which you do not fully trust.

Custom export commands also have a setting that allows you to run them with or without shell access. We recommend you keep this setting off to run the command directly. Some commands may not work this way, and require a shell. Try to avoid this, as running a command inside a shell will give would-be attackers more potential ways of put you at risk.

::: tip Rule of thumb
Always treat all exports and imports as potentially unsafe.
:::
