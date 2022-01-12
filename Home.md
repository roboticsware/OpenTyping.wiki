> # How to start a build

### 1. Download source code by git clone
* `git clone https://github.com/roboticsware/OpenTyping`

### 2. Configure NuGet package manager 
* You may get this kind of error when you start to build the project: 
      `The reference component "xyz" could not be found.`
It's because NuGet packet manager should be configured. In Microsoft Visual Studio 2022 (might be different in older versions) go to 
_Tools->NuGet Package Manager->Package Manager Settings->Package sources_. And add the following to name and source field:
**Name**: nuget.org
**Source**: https://www.nuget.org/api/v2/

### 3. Disable ClickOnce
* If you see the error `Unable to find manifest signing certificate in the certificate store`. You need to disable ClickOnce signing.
Click the right side of the mouse on _Solution panel->Properties->Signing_. Then uncheck _Sign the ClickOnce manifest_. Now you should not have any errors with buidling.


***
> # "Build"ni qanday boshlash

### 1. git clone orqali manba kodlarni yuklab olish 
* `git clone https://github.com/roboticsware/OpenTyping`

### 2. NuGet paket menejirini sozlash 
* Loyihani build qilishda quyidagi xatolikka duch kelishingiz mumkin: 
      `The reference component "xyz" could not be found.`
Buni to'g'irlash uchun NuGet paket menejirini sozlash kerak. Microsoft Visual Studio 2022 (Eski versiyalarida boshqacha bo'lishi mumkin) da
_Tools->NuGet Package Manager->Package Manager Settings->Package sources_  ga kiring. Name va Source maydonlariga quyidagilarni kiritng:
**Name**: nuget.org
**Source**: https://www.nuget.org/api/v2/

### 3. ClickOnce o'chirish
* `Unable to find manifest signing certificate in the certificate store` kabi xatolik chiqsa, quyidagilarni amalga oshiring:
Sichqonchani o'ng tomonini bosib _Solution panel->Properties->Signing_ ga kiring. Keyin _Sign the ClickOnce manifest_ ni o'chiring. Endi xatolik chiqmasligi kerak.

