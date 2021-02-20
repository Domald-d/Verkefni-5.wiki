5.1 Rafþéttar (e. capasitors)
2. Hver er munurinn á rafhlöðu og rafþétti?
Munurinn er að rafhlaða býr til rafmagn með chemical reaction en Rafþéttir eða capasitor hleður inn á sig rafmagni frá t.d batterýi eða öðrum hlutum
og hleypir svo því rafmagni út ef af straumurinn í rás minnkar svo að hann jafnist út einn af kostum rafþétta er að hann getur hleypt miklum mæli af straum hraðar en batterý í einu sem er gott ef að það vantar mikinn straum í hvelli.

5.2 Servo Motors
1. Afhverju er heppilegt að nota rafþéttir með servo motor?
stundum getur servo mótorinn verið leiðinlegt ef þú keyrir það beint úr arduino settinu ástæðan er sú að servo mótorinn notar mikinn straum og getur verið leiðinlegur í byrjun þegar kveikt er á honum og þá koma vandamál eins og að arduino boardið endurræsir sig
til að koma í veg fyrir það er notaður rafþettir vanalega á bilinu frá 470 uF til 1000 uF
rafþéttirinn gemyir auka straum og þegar þú kveikir á servo mótornum notar hann hleðslu frá rafþéttinum og arduino hleðslunni.

2. Hvað snýst servo motor margar gráður þegar hár púls (e. pulse) varir í 1.5 millisekúndur?
þegar púls er 1.5 millisekúndur snýst servo motorinn í 90 gráður, ef púls er hár í 1.5 millisekúndu þá verður servo motorin í center posistion

3. Í Controlling Servo with Potentiometer er map fallið notað. Útskýrðu hvernig fallið virkar og hvað allar (5) inntaksbreyturnar þýða.
int angle = map(reading, 0, 1023, 0, 180); Map fallið kortaleggur hvert mótorinn snýr frá 0 gráðum upp í 180 gráður
int servoPin = 9; kóði sem segir hvar servo mótor pinnin fer í arduino inputi sem myndi vera númer 9
int angle = 0; er kóði sem geymir hvar servo mótor er í gráðum
int reading = analogRead(potPin); reading fallið les analog pin eða þegar við segjum servo að færa sig um gráður frá bilinu 0 til 1023 vanalega
Map fallið er notað vanalega með reading fallinu til að því það kortleggur hversu margar gráður servo getur virkilega farið sem er bara 180 svo
(reading, 0, er byrjunar gráða, 1023, er hæsta sem reading fallið fer í gráðum, nú kemur map function gráður 0, minnsta gráða eða byrjunar gráða.,180)sem er hæsta gráða sem servo motor getur farið upp í því hann fer bara 180 gráður.

5.3 Skrefamótorar (e. stepper motors)
1.Hvernig er skrefamótor ólíkur hefðbundnum DC mótor?
skrefamótorar eru vanalega notaðir í open loop circuit en DC motor eða direct current motor eru notaðir mest í closed loop circuit
það er auðveldara að stjórna skrefamótora með hjálp microprocessors og með öðrum processorum en á móti er erfiðara að stjórna direct current motors
Skrefamótor er ekki með neina bursta en direct current motor notar bursta sem vanalega eyðast upp eftir einhvern ákveðinn tíma sem getur búið til eld eða neysta
gangurinn á skrefamótor er hækkanleg og vanalega limitaður á hversu stór skrefin/steps eru á meðan Direct current motor er stjórnaður með meiri nákvæmni og staðsettur nákvæmlega
Feedback stjórnun á direct current motor gefur hraðari viðtaks tíma heldur en skrefa mótor
Skrefamótor getur misstigið skref og misst stjórn ef hann er overloadaður og erfiðara að finna villuboð, en á móti eru direct current motorar með overload varnir og eru góðir í að detta í gang þegar þeir finna að það er mikill pressa eða notkun og passa að ekkert skemmist

2. Í myndbandinu er talað um að skrefamótorar séu t.d. notaðir í 3d prentara, nefndu tvö önnur dæmi þar sem skrefamótorar nýtast betur en aðrar gerðir mótora.
Skrefamótorar eru mest notaðir í tölvukerfi og annars konar tölvu vinnu þar sem þeir nota mikið af input púlsum
notaðir rosa mikið í videó spólu spilara og harðadiska spilara prentara og líka í rafmangs úr og sumir af skrefamótorunum eru notaðir í að koma geimflaugum út í geim

#Tenglar af kóðum notaðir fyrir Servo motor potentiometer og fyrir Accel stepper skrefamótor  Skrefamótor þarf arduino library til að virka sem heitir Accelstepper Library og er ekki hægt að nota kóða án þess að hafa það extension
[Servo Motor arduino kóði til að nota potentiometer](https://lastminuteengineers.com/servo-motor-arduino-tutorial/#controlling-servo-with-a-potentiometer)

[Kóði til að láta stepper motor virka með arduino accelstepper](https://lastminuteengineers.com/28byj48-stepper-motor-arduino-tutorial/#arduino-code-using-accelstepper-library)

[hlekkur á upplýsingar um Accelstepper Library og hvað það gerir](http://www.airspayce.com/mikem/arduino/AccelStepper/)