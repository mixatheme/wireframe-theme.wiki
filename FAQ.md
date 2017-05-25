NOTE: THIS WIKI PAGE WAS WRITTEN WAY BACK IN 2015 FOR WIREFRAME ALPHA. WE ARE CURRENTLY IN THE PROCESS OF UPDATING THESE DOCS HOPEFULLY FOR A JUNE 2017 RELEASE. THANK YOU FOR YOUR PATIENCE.

Questions? You've come to the right place my friend. If you don't see anything here you need, mosey on over to the Issues area (don't forget to search _closed_ issues). Wireframe aims to be community-driven by talented volunteers and likeminded peeps. Play nice 👍 

## Table of Contents

* [Troubleshooting](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#troubleshooting)
* [Extending](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#extending)
* [Automation](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#automation)
* [Coding Standards](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#coding-standards)
* [Object-Oriented Programming](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#object-oriented-programming)
* [Licensing](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#licensing)
* [About Us](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#about-us)

## Troubleshooting

#### I'm having a hard time learning Wireframe Theme.
No problem, the community is here for you. Wireframe Theme can be an educational project for novice Developers or a rapid deployment process for experienced Developers. We hope the Wireframe Theme community will grow over time with all experience levels. Head on over to the Issues area and see if a volunteer can help with your scenario.

#### Why does Wireframe Theme do Y when it should do X?
We created Wireframe Theme to suit _our own internal workflow_, hoping that others may find our work useful and educational. All Developers have their preferred coding methods. Please feel free to reach out to us if you think Wireframe Theme can do something better!

#### Where are all the neat features?
Wireframe Theme is not a theme with bloated features. Developers use Wireframe Theme as a starting point, roll their own features, then release their themes to the public. Consumers install Wireframe Theme because they enjoy simplicity, are versed in front-end design or wish to learn a little bit of Object Oriented Programming.

[Top](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#table-of-contents)

## Extending

#### Is Wireframe Theme a framework?
Maybe. There are many cool "[_Theme Frameworks_](https://codex.wordpress.org/Theme_Frameworks)" in the WordPress ecosystem today. Wireframe Theme was built with the intent of utilizing WordPress Core functionality as much as possible—without "_locking_" or burdening the End-User with an unfamiliar toolkit. Wireframe Theme can certainly be used as a framework.

#### How do I use Wireframe Theme as a starter theme?
Fork it! Assuming your IDE is up-and-running, we recommend you initially setup Wireframe Theme for [_Unit Testing_](https://codex.wordpress.org/Theme_Unit_Test) and then allocate time for some _Discovery_. Familiarize yourself with the Wireframe Theme front-end presentation. After you're comfy seeing how Wireframe Theme looks, now you're ready to dig into template files, JavaScript SCSS, class files, etc. Poke around in the `wireframe_dev` directory. After you're done with your _Discovery_ phase, you're ready for Development.

#### Which files do I need to modify?
Any. Most Developers will only need to add/edit styles and templates for Wireframe Theme to match their mock-ups. Advanced Developers who wish to add more features to Wireframe will most likely begin modding the `wireframe.php` file, the `Customizer` object, or any other file to meet their requirements. There is no "_de facto_" way to extend Wireframe Theme.

Remember: Wireframe Theme was built with an OOP approach in mind. Wireframe Theme is very modular by design, de-coupled and most things can be swapped in and out.

#### Can I remove code comments from Wireframe Theme files?
Yes. If you're using Wireframe Theme as a starter theme, you may wish to trim/remove any extraneous code or comments you don't need from Wireframe prior to packaging or distributing your theme to a marketplace. Just about every line of code in Wireframe Theme is commented for completeness and educational purposes. **Note:** If you use [_phpDocumentor_](https://www.phpdoc.org/) (optional) with your theme, you may wish to keep much of the comments intact.

[Top](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#table-of-contents)

## Automation

#### Does Wireframe Theme support CSS pre-processing?
Yes. We use the `SCSS` syntax of [SASS](http://sass-lang.com/) or `.scss` files. **We don't support LESS**. But feel free to re-compile using the syntax and compiler/[wrapper](http://sass-lang.com/libsass) of _your_ choice. [Learn More](https://css-tricks.com/sass-vs-less/)

#### Does Wireframe Theme autoload classes?
Yes. We autoload with [Composer](https://getcomposer.org/) and support PSR-4. You should take a look at the `../themes/wireframe-theme/composer.json` file for more details. If you don't wish to support autoloading, simply remove it and include/instantiate your classes _your way_. [Learn More](https://github.com/mixatheme/Wireframe/wiki/Wireframe-Classes)

#### Does Wireframe Theme use Composer for dependencies?
Not out-of-the-box. We've opted to not enforce Composer dependencies because some Developers don't use Composer. However, Wireframe is currently pre-packaged with a `composer.json` file for autoloading classes, therefore, Developers can still integrate Composer to suit their own requirements.

#### Does Wireframe Theme use Task Runners?
No. We don't enforce _package managers_ or _task runners_ because you shouldn't feel "_over-stacked_" or "_locked-down_" to what _we_ use. Wireframe Theme is a WordPress theme—not a large scale project for Enterprise. The amount of time/work involved setting up an environment, learning a new syntax/language, maintaining certain tasks, training, all outweigh the fact that Wireframe is just a theme. Any Developer already familiar and using an Automation workflow will probably have it set up by the time you read this paragraph.

[Top](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#table-of-contents)

## Coding Standards

#### What PHP Coding Standards should I use?
If you wish to contribute to Wireframe Theme then [_WPCS_](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards) is required. For **our workflow**, we adhere to [WordPress Coding Standards](https://codex.wordpress.org/WordPress_Coding_Standards) and a few [PSR](http://www.php-fig.org/psr)'s to future-proof Wireframe. If you don't think you'll be contributing to Wireframe then you can scale with any Coding Standards **you feel** most compliant with ([_PEAR_](https://pear.php.net/manual/en/standards.php), [_PHPCS_](https://github.com/squizlabs/PHP_CodeSniffer), [_WPCS_](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards), [_PSR_](http://www.php-fig.org/psr), etc.). We won't preach. Standards are ultimately up to Developers and Teams.

#### Does Wireframe Theme use PSR's?
Yes. We've adopted a hybrid [PSR-4](http://www.php-fig.org/psr/psr-4/) for autoloading. We've begun using the proposed [PSR-5](https://github.com/phpDocumentor/fig-standards/tree/master/proposed) for [DocBlocks](https://www.phpdoc.org/docs/latest/index.html). We use [PSR-2](http://www.php-fig.org/psr/psr-2/) at our discretion. Fully compliant PSR adoption is not currently possible with [WordPress Coding Standards](https://codex.wordpress.org/WordPress_Coding_Standards), minimum system requirements and backwards compatibility. Although we are very conscience of PSR while we code Wireframe, we lean more towards WPCS above all. Therefore, we're aligned using _hybrid_ standards to stay forward-thinking. Take a look at this [Trac ticket](https://core.trac.wordpress.org/ticket/23357) for some insight. You don't need to use PSR whatsoever.

#### Is Wireframe Theme compatible with PHPCS?
Yes. However, since we use PSR and other OOP patterns in our **class files**, [PHPCS](https://github.com/squizlabs/PHP_CodeSniffer) + [WPCS](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards) may throw some unexpected errors or false positives for Wireframe **classes**. For example, we use DI for object dependencies. [WPCS](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards) will throw an error for, "_Unknown type hint._" Also, some file structures are capitalized. This may throw [WPCS](https://github.com/WordPress-Coding-Standards/WordPress-Coding-Standards) errors, just FYI.

[Top](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#table-of-contents)

## Object-Oriented Programming

#### Do I need to know OOP to use Wireframe Theme?
Yes. Since you're using Wireframe Theme, you probably wish to learn OOP or already know OOP. The Wireframe Theme architecture has already been built for you. At the basic starter theme level, you can swap some assets or modify some code and you're done. At the more advanced level, you can use Wireframe Theme as a boilerplate to facilitate professional OOP child theme development.

#### How can I learn OOP?
Read, read, and more reading! But if you don't like reading, you should checkout the [Derek Banas YouTube channel](https://www.youtube.com/user/derekbanas). OOP is not for everyone. Some people enjoy using OOP. Some people prefer procedual programming. We hope you can at least have an educational takeaway from using OOP alongside WordPress Theme Development.

[Top](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#table-of-contents)

## Licensing

#### What license does Wireframe Theme use?
[GPLv2](https://github.com/mixatheme/wireframe-theme/blob/master/LICENSE). We use libraries which are compatible with GPL version 2. [Click here](http://www.gnu.org/licenses/license-list.en.html#SoftwareLicenses) to learn more about overall GPL-compatible licenses.

#### Can I clone Wireframe Theme, modify it, then sell my theme?
Yes! This is exactly what Wireframe Theme was created for: derivative works. It's up to you if you wish to sell your theme or not. Please keep in mind: your derivative work and the packaged libraries you use must also be GPL-compatible/compliant. **Do not use** "[_split licensing_](https://ma.tt/2015/07/licenses-going-dutch/)."

#### Can I just buy a Pro version of Wireframe Theme?
No. We developed Wireframe Theme for 1 purpose only: challenge ourselves to build an object-oriented WordPress theme, then release it to the public under the GPL for educational purposes. We sell commercial products, but Wireframe Theme is totes free without any kind of "_Pro_" version or "_Freemium_" model. Ain't nobody got time for 🐮  💩 

[Top](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#table-of-contents)

## About Us

#### Who is MixaTheme?
MixaTheme is a WordPress development studio founded by Tada Burke.

#### Who is Tada Burke?
Tada Burke is a Creative Director (who codes) based in Washington, DC USA.

#### How do I pronounce Tada?
Tada Burke has a Thai first name and an Irish last name. He's Thairish! The proper way to pronounce his name is: Tah-da (rhymes with Prada or Dada-ism). Stop laughing :tada: But it's okay if you say it wrong **the first time** (loud echo).

[Top](https://github.com/mixatheme/wireframe-theme/wiki/FAQ#table-of-contents)