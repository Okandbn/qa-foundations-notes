# Day 001 - QA Foundations

## QA Nedir?

QA = Quality Assurance.

QA'nin gorevi sadece bug bulmak degildir. Yazilimin requirement'lari karsilayip karsilamadigini test eder, problemleri tekrar olusturur, evidence toplar, bug report yazar ve fix sonrasinda retest yapar.

## Expected Result vs Actual Result

Expected Result = Olmasi gereken sonuc.
Actual Result = Gercekte olusan sonuc.

Ornek:

Expected Result:
Kullanici gecerli email ve sifre ile giris yapabilmeli.

Actual Result:
Kullanici giris yapamadi ve hata mesaji gordu.

## Bug Report

Bug Report temel alanlari:

- Title
- Steps to Reproduce
- Expected Result
- Actual Result
- Environment
- Evidence
- Severity
- Priority

Ornek Bug:

Title:
In-stock product cannot be added to cart

Steps to Reproduce:
1. Gecerli kullanici ile login ol.
2. Stokta olan urunu ac.
3. Add to Cart butonuna bas.
4. Sepeti kontrol et.

Expected Result:
Urun sepete eklenmeli.

Actual Result:
Urun sepete eklenmedi.

Status:
Fail

Severity:
High

Priority:
High

Evidence:
Screenshot, video, console error, network response veya log.

Environment:
Cihaz, isletim sistemi, browser, app version ve test ortami.

## Severity vs Priority

Severity = Bug'in teknik olarak ne kadar ciddi oldugu.
Priority = Bug'in ne kadar acil duzeltilmesi gerektigi.

Ornek:
Odeme sistemi calismiyor:
Severity High, Priority High.

Yanlis logo var ve yarin buyuk kampanya basliyor:
Severity Low, Priority High.

## Verification vs Validation

Verification = Urunu dogru sekilde mi gelistiriyoruz?
Requirement veya tasarim incelemek buna ornektir.

Validation = Ortaya cikan urun gercekten calisiyor mu ve kullanici ihtiyacini karsiliyor mu?
Uygulamayi acip login testi yapmak buna ornektir.

## SDLC vs STLC

SDLC = Software Development Life Cycle.

Requirement -> Design -> Development -> Testing -> Deployment -> Maintenance

STLC = Software Testing Life Cycle.

Requirement Analysis -> Test Planning -> Test Case Design -> Test Execution -> Bug Reporting -> Test Closure

## Test Levels

Unit Testing:
Tek bir fonksiyon veya kucuk parcayi izole test eder.

Integration Testing:
Iki veya daha fazla component'in birlikte dogru calisip calismadigini test eder.

System Testing:
Butun sistemi uctan uca test eder.

Acceptance Testing:
Sistemin business veya kullanici requirement'larini karsilayip karsilamadigini kontrol eder.

## Test Types

Functional Testing:
Ozellik beklenen isi yapiyor mu?

Non-Functional Testing:
Sistem isi ne kadar iyi yapiyor?
Ornek: performance, security, usability.

Regression Testing:
Yeni degisiklik eski calisan ozellikleri bozdu mu?

Smoke Testing:
Yeni build'in kritik fonksiyonlari ayakta mi?

Sanity Testing:
Belirli bir fix veya degisen alan hizlica calisiyor mu?

Exploratory Testing:
Onceden belirlenmis adimlara tamamen bagli kalmadan uygulamayi kesfederek test etmek.

Positive Testing:
Gecerli veri ile beklenen davranisi test etmek.

Negative Testing:
Gecersiz veri ile sistemin dogru tepki verip vermedigini test etmek.

## Test Scenario vs Test Case

Test Scenario:
Neyi test edecegimi soyler.

Ornek:
Verify that a user can login with valid credentials.

Test Case:
Nasil test edecegimi adim adim soyler.

Test Case alanlari:

- Test Case ID
- Title
- Preconditions
- Test Data
- Test Steps
- Expected Result
- Actual Result
- Status

## Example Test Case

Test Case ID:
TC_CART_001

Title:
Add an in-stock product to the cart

Preconditions:
- User is logged in.
- Product is in stock.

Test Data:
- User email
- Password
- Product ID
- Stock value

Test Steps:
1. Urun detay sayfasini ac.
2. Urunun stokta oldugunu kontrol et.
3. Add to Cart butonuna bas.
4. Sepeti ac.

Expected Result:
Urun sepete eklenmeli ve sepette gorunmeli.

Actual Result:
Urun basariyla sepete eklendi.

Status:
Pass

## Failed Test Debugging

Senaryo:
Kullanici Add to Cart butonuna basiyor ama urun sepete eklenmiyor.

Network evidence:
POST /cart -> 500 Internal Server Error

Finding:
Istek backend'e ulasiyor ama API HTTP 500 donuyor.

Sorun backend/API tarafinda gorunuyor.

Ancak root cause kesin olarak sunlardan biri olabilir:
- Backend code
- Database
- Configuration
- Another service
- Infrastructure

QA kaniti raporlamali ve kanitlanmamis root cause iddiasinda bulunmamali.

## 10 QA Technical Terms

1. Quality Assurance:
Software kalitesini guvence altina alma sureci.

2. Bug:
Yazilimdaki hata veya beklenmeyen davranis.

3. Requirement:
Sistemin ne yapmasi gerektigini tanimlayan beklenti.

4. Expected Result:
Test sonucunda olmasi gereken davranis.

5. Actual Result:
Test sonucunda gercekte olan davranis.

6. Severity:
Bug'in teknik etkisinin ne kadar ciddi oldugu.

7. Priority:
Bug'in ne kadar acil duzeltilmesi gerektigi.

8. Test Case:
Bir ozelligi test etmek icin kullanilan adimlar ve kosullar.

9. Regression Testing:
Yeni bir degisiklikten sonra eski ozelliklerin bozulup bozulmadigini kontrol etmek.

10. Evidence:
Bug'i kanitlamak veya arastirmak icin kullanilan screenshot, video, log, console veya network bilgisi.

## 5 Interview Questions

1. Severity ve Priority arasindaki fark nedir?

Severity bug'in teknik etkisidir.
Priority bug'in ne kadar acil duzeltilmesi gerektigidir.

2. Verification ve Validation arasindaki fark nedir?

Verification:
Urunu dogru sekilde mi gelistiriyoruz?

Validation:
Ortaya cikan urun gercekten kullanici ihtiyacini karsiliyor mu?

3. Smoke Testing ve Sanity Testing arasindaki fark nedir?

Smoke Testing:
Yeni build'in kritik fonksiyonlari genel olarak calisiyor mu?

Sanity Testing:
Belirli bir degisiklik veya bug fix dogru calisiyor mu?

4. Test Scenario ve Test Case arasindaki fark nedir?

Test Scenario:
Neyi test edecegimi soyler.

Test Case:
Nasil test edecegimi adim adim soyler.

5. Iyi bir Bug Report neler icermelidir?

- Title
- Steps to Reproduce
- Expected Result
- Actual Result
- Environment
- Evidence
- Severity
- Priority

## Daily Summary

Today I learned the basic role of QA and how testing fits into software development.

I practiced test scenarios, test cases and bug reports while learning severity, priority, validation, regression, smoke, sanity and exploratory testing.

I also learned how QA investigates failed tests using evidence without making unsupported assumptions about the root cause.
