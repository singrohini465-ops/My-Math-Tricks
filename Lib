import 'package:flutter/material.dart';
import 'package:shared_preferences/shared_preferences.dart';

Future<void> main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final prefs = await SharedPreferences.getInstance();
  runApp(MyMathsTricksApp(prefs: prefs));
}

const navy = Color(0xFF142B4A);
const blue = Color(0xFF246BCE);

class MyMathsTricksApp extends StatefulWidget {
  final SharedPreferences prefs;
  const MyMathsTricksApp({super.key, required this.prefs});
  @override
  State<MyMathsTricksApp> createState() => _MyMathsTricksAppState();
}

class _MyMathsTricksAppState extends State<MyMathsTricksApp> {
  late bool hindi = widget.prefs.getBool('hindi') ?? false;
  void toggleLanguage() async {
    setState(() => hindi = !hindi);
    await widget.prefs.setBool('hindi', hindi);
  }
  @override
  Widget build(BuildContext context) => MaterialApp(
    title: 'My Maths Tricks',
    debugShowCheckedModeBanner: false,
    theme: ThemeData(
      colorScheme: ColorScheme.fromSeed(seedColor: blue),
      scaffoldBackgroundColor: const Color(0xFFF4F7FC),
      useMaterial3: true,
      appBarTheme: const AppBarTheme(backgroundColor: navy, foregroundColor: Colors.white),
    ),
    home: HomeScreen(prefs: widget.prefs, hindi: hindi, onLanguage: toggleLanguage),
  );
}

class Topic {
  final String id, en, bn, hi, bnIntro, hiIntro, bnFormula, hiFormula, bnExample, hiExample;
  const Topic(this.id, this.en, this.bn, this.hi, this.bnIntro, this.hiIntro,
      this.bnFormula, this.hiFormula, this.bnExample, this.hiExample);
  String title(bool h) => h ? hi : bn;
  String intro(bool h) => h ? hiIntro : bnIntro;
  String formula(bool h) => h ? hiFormula : bnFormula;
  String example(bool h) => h ? hiExample : bnExample;
}

const topicData = <Topic>[
 Topic('percentage','Percentage','শতকরা','प्रतिशत',
  'শতকরা অর্থ প্রতি ১০০-তে কত। ভগ্নাংশকে শতকরায় রূপান্তর করতে ১০০ দিয়ে গুণ করতে হয়।',
  'प्रतिशत का अर्थ है प्रति 100 में कितना। भिन्न को प्रतिशत में बदलने के लिए 100 से गुणा करें।',
  'শতকরা = (অংশ ÷ মোট) × ১০০',
  'प्रतिशत = (भाग ÷ कुल) × 100',
  '২০০-এর ২৫% = ২০০ × ২৫/১০০ = ৫০।',
  '200 का 25% = 200 × 25/100 = 50।'),
 Topic('profit','Profit & Loss','লাভ ও ক্ষতি','लाभ और हानि',
  'বিক্রয়মূল্য ক্রয়মূল্যের বেশি হলে লাভ এবং কম হলে ক্ষতি হয়।',
  'विक्रय मूल्य, क्रय मूल्य से अधिक हो तो लाभ और कम हो तो हानि होती है।',
  'লাভ = বিক্রয়মূল্য − ক্রয়মূল্য; লাভ% = (লাভ ÷ ক্রয়মূল্য) × ১০০',
  'लाभ = विक्रय मूल्य − क्रय मूल्य; लाभ% = (लाभ ÷ क्रय मूल्य) × 100',
  '১০০ টাকায় কিনে ১২০ টাকায় বিক্রি: লাভ ২০ টাকা, লাভ ২০%।',
  '100 रुपये में खरीदकर 120 रुपये में बेचा: लाभ 20 रुपये, लाभ 20%।'),
 Topic('ratio','Ratio & Proportion','অনুপাত ও সমানুপাত','अनुपात और समानुपात',
  'একই ধরনের দুটি রাশির তুলনাকে অনুপাত বলে। অনুপাতকে a:b আকারে লেখা হয়।',
  'एक ही प्रकार की दो राशियों की तुलना अनुपात कहलाती है। इसे a:b के रूप में लिखते हैं।',
  'a:b = a/b; সমানুপাত হলে a:b = c:d এবং ad = bc',
  'a:b = a/b; समानुपात में a:b = c:d और ad = bc',
  '২:৩ অনুপাতে মোট ২৫ হলে অংশ দুটি ১০ ও ১৫।',
  '2:3 के अनुपात में कुल 25 हो तो भाग 10 और 15 होंगे।'),
 Topic('average','Average','গড়','औसत',
  'কয়েকটি সংখ্যার যোগফলকে মোট সংখ্যার পরিমাণ দিয়ে ভাগ করলে গড় পাওয়া যায়।',
  'कुछ संख्याओं के योग को कुल संख्याओं की संख्या से भाग देने पर औसत मिलता है।',
  'গড় = সংখ্যাগুলির যোগফল ÷ মোট সংখ্যা',
  'औसत = संख्याओं का योग ÷ कुल संख्याएँ',
  '১০, ২০, ৩০-এর গড় = ৬০ ÷ ৩ = ২০।',
  '10, 20, 30 का औसत = 60 ÷ 3 = 20।'),
 Topic('si','Simple Interest','সরল সুদ','साधारण ब्याज',
  'মূলধনের উপর নির্দিষ্ট সময়ের জন্য একই হারে যে সুদ হিসাব হয় তাকে সরল সুদ বলে।',
  'मूलधन पर निश्चित समय के लिए समान दर से मिलने वाला ब्याज साधारण ब्याज कहलाता है।',
  'সরল সুদ = (মূলধন × হার × সময়) ÷ ১০০',
  'साधारण ब्याज = (मूलधन × दर × समय) ÷ 100',
  'মূলধন ১০০০, হার ৫%, সময় ২ বছর: সুদ = ১০০ টাকা।',
  'मूलधन 1000, दर 5%, समय 2 वर्ष: ब्याज = 100 रुपये।'),
 Topic('timework','Time & Work','সময় ও কাজ','समय और कार्य',
  'কাজের পরিমাণ স্থির থাকলে কর্মীর সংখ্যা বাড়লে কাজ শেষ করার সময় কমে।',
  'कार्य समान हो तो काम करने वालों की संख्या बढ़ने पर समय कम होता है।',
  'এক দিনে কাজ = ১ ÷ মোট দিনের সংখ্যা',
  'एक दिन का कार्य = 1 ÷ कुल दिनों की संख्या',
  'A ১০ দিনে কাজ করলে A-এর এক দিনের কাজ ১/১০।',
  'A किसी काम को 10 दिन में करे तो एक दिन का काम 1/10 है।'),
 Topic('speed','Speed, Time & Distance','গতি, সময় ও দূরত্ব','चाल, समय और दूरी',
  'দূরত্ব, সময় ও গতির মধ্যে সরাসরি সম্পর্ক রয়েছে। একক একই রাখতে হবে।',
  'दूरी, समय और चाल में सीधा संबंध है। इकाइयाँ समान रखें।',
  'গতি = দূরত্ব ÷ সময়',
  'चाल = दूरी ÷ समय',
  '১২০ কিমি পথ ৩ ঘণ্টায় গেলে গতি ৪০ কিমি/ঘণ্টা।',
  '120 किमी दूरी 3 घंटे में तय हो तो चाल 40 किमी/घंटा।'),
 Topic('number','Number System','সংখ্যা পদ্ধতি','संख्या पद्धति',
  'স্বাভাবিক, পূর্ণ, পূর্ণসংখ্যা, মূলদ ও অমূলদ সংখ্যা—সংখ্যা পদ্ধতির গুরুত্বপূর্ণ অংশ।',
  'प्राकृतिक, पूर्ण, पूर्णांक, परिमेय और अपरिमेय संख्याएँ संख्या पद्धति के मुख्य भाग हैं।',
  'দুটি সংখ্যার জন্য: HCF × LCM = সংখ্যাদ্বয়ের গুণফল',
  'दो संख्याओं के लिए: HCF × LCM = दोनों संख्याओं का गुणनफल',
  '১২ ও ১৮-এর HCF ৬ এবং LCM ৩৬; ৬ × ৩৬ = ১২ × ১৮।',
  '12 और 18 का HCF 6 तथा LCM 36; 6 × 36 = 12 × 18।'),
 Topic('mensuration','Mensuration','পরিমিতি','क्षेत्रमिति',
  'ক্ষেত্রফল, পরিসীমা ও আয়তন নির্ণয়ের সূত্র এই অধ্যায়ে শেখা হয়।',
  'क्षेत्रफल, परिमाप और आयतन निकालने के सूत्र इस अध्याय में सीखते हैं।',
  'আয়তক্ষেত্রের ক্ষেত্রফল = দৈর্ঘ্য × প্রস্থ',
  'आयत का क्षेत्रफल = लंबाई × चौड़ाई',
  'দৈর্ঘ্য ৮ ও প্রস্থ ৫ হলে ক্ষেত্রফল ৪০ বর্গ একক।',
  'लंबाई 8 और चौड़ाई 5 हो तो क्षेत्रफल 40 वर्ग इकाई।'),
 Topic('simplification','Simplification','সরলীকরণ','सरलीकरण',
  'BODMAS নিয়ম মেনে বন্ধনী, ঘাত, ভাগ, গুণ, যোগ ও বিয়োগের ক্রম অনুসরণ করতে হয়।',
  'BODMAS के अनुसार कोष्ठक, घात, भाग, गुणा, जोड़ और घटाव का क्रम अपनाएँ।',
  'BODMAS: Bracket, Order, Division, Multiplication, Addition, Subtraction',
  'BODMAS: Bracket, Order, Division, Multiplication, Addition, Subtraction',
  '৮ + ১২ ÷ ৩ = ৮ + ৪ = ১২।',
  '8 + 12 ÷ 3 = 8 + 4 = 12।'),
];

class Question {
 final String bn, hi, explanationBn, explanationHi;
 final List<String> bnOptions, hiOptions;
 final int answer;
 final String topicId;
 const Question(this.bn, this.hi, this.bnOptions, this.hiOptions, this.answer,
   this.explanationBn, this.explanationHi, this.topicId);
}
const questionBank = <Question>[
 Question('২০০-এর ২৫% কত?','200 का 25% कितना है?', ['২৫','৪০','৫০','৭৫'], ['25','40','50','75'], 2,'২৫% = ১/৪; ২০০ ÷ ৪ = ৫০।','25% = 1/4; 200 ÷ 4 = 50।','percentage'),
 Question('একটি জিনিস ১০০ টাকায় কিনে ১২০ টাকায় বিক্রি করলে লাভ কত শতাংশ?','100 रुपये में वस्तु खरीदकर 120 में बेचने पर लाभ प्रतिशत कितना है?', ['১০%','১৫%','২০%','২৫%'], ['10%','15%','20%','25%'], 2,'লাভ ২০ টাকা। (২০ ÷ ১০০) × ১০০ = ২০%।','लाभ 20 रुपये। (20 ÷ 100) × 100 = 20%।','profit'),
 Question('২:৩ অনুপাতে মোট ২৫ হলে বড় অংশ কত?','2:3 के अनुपात में कुल 25 हो तो बड़ा भाग कितना है?', ['১০','১২','১৫','১৮'], ['10','12','15','18'], 2,'মোট অংশ ৫; বড় অংশ = ২৫ × ৩/৫ = ১৫।','कुल भाग 5; बड़ा भाग = 25 × 3/5 = 15।','ratio'),
 Question('১০, ২০, ৩০-এর গড় কত?','10, 20, 30 का औसत कितना है?', ['১৫','২০','২৫','৩০'], ['15','20','25','30'], 1,'যোগফল ৬০; ৬০ ÷ ৩ = ২০।','योग 60; 60 ÷ 3 = 20।','average'),
 Question('১০০০ টাকার ৫% হারে ২ বছরের সরল সুদ কত?','1000 रुपये पर 5% वार्षिक दर से 2 वर्ष का साधारण ब्याज कितना?', ['৫০','৭৫','১০০','১২৫'], ['50','75','100','125'], 2,'(১০০০ × ৫ × ২) ÷ ১০০ = ১০০।','(1000 × 5 × 2) ÷ 100 = 100।','si'),
 Question('A একা ১০ দিনে কাজ শেষ করে। এক দিনে কত কাজ করে?','A अकेले काम 10 दिन में करता है। एक दिन का काम कितना?', ['১/৫','১/১০','১/১৫','১/২০'], ['1/5','1/10','1/15','1/20'], 1,'এক দিনের কাজ = ১ ÷ ১০ = ১/১০।','एक दिन का काम = 1 ÷ 10 = 1/10।','timework'),
 Question('১২০ কিমি পথ ৩ ঘণ্টায় গেলে গতি কত?','120 किमी दूरी 3 घंटे में तय करने पर चाल कितनी होगी?', ['৩০','৪০','৫০','৬০ কিমি/ঘণ্টা'], ['30','40','50','60 किमी/घंटा'], 1,'গতি = ১২০ ÷ ৩ = ৪০ কিমি/ঘণ্টা।','चाल = 120 ÷ 3 = 40 किमी/घंटा।','speed'),
 Question('১২ ও ১৮-এর HCF কত?','12 और 18 का HCF कितना है?', ['৩','৬','৯','১২'], ['3','6','9','12'], 1,'১২ ও ১৮-এর সর্বোচ্চ সাধারণ গুণনীয়ক ৬।','12 और 18 का महत्तम समापवर्तक 6 है।','number'),
 Question('৮ + ১২ ÷ ৩ = কত?','8 + 12 ÷ 3 कितना है?', ['৬','১২','২০','২৪'], ['6','12','20','24'], 1,'আগে ভাগ: ১২ ÷ ৩ = ৪; তারপর ৮ + ৪ = ১২।','पहले भाग: 12 ÷ 3 = 4; फिर 8 + 4 = 12।','simplification'),
 Question('দৈর্ঘ্য ৮ ও প্রস্থ ৫ হলে আয়তক্ষেত্রের ক্ষেত্রফল কত?','लंबाई 8 और चौड़ाई 5 हो तो आयत का क्षेत्रफल कितना?', ['১৩','২৬','৪০','৮০'], ['13','26','40','80'], 2,'ক্ষেত্রফল = ৮ × ৫ = ৪০ বর্গ একক।','क्षेत्रफल = 8 × 5 = 40 वर्ग इकाई।','mensuration'),
];

class HomeScreen extends StatefulWidget {
 final SharedPreferences prefs;
 final bool hindi;
 final VoidCallback onLanguage;
 const HomeScreen({super.key, required this.prefs, required this.hindi, required this.onLanguage});
 @override
 State<HomeScreen> createState() => _HomeScreenState();
}
class _HomeScreenState extends State<HomeScreen> {
 String exam = 'SSC GD';
 bool get h => widget.hindi;
 String s(String bn, String hi) => h ? hi : bn;
 int get attempts => widget.prefs.getInt('attempts') ?? 0;
 int get best => widget.prefs.getInt('best') ?? 0;
 @override
 Widget build(BuildContext context) => Scaffold(
  appBar: AppBar(title: const Text('My Maths Tricks', style: TextStyle(fontWeight: FontWeight.bold)),
    actions: [TextButton(onPressed: widget.onLanguage, child: Text(h ? 'हिंदी' : 'বাংলা', style: const TextStyle(color: Colors.white, fontWeight: FontWeight.bold))) ]),
  body: ListView(padding: const EdgeInsets.all(16), children: [
   Container(padding: const EdgeInsets.all(18), decoration: BoxDecoration(
    gradient: const LinearGradient(colors: [navy, blue]), borderRadius: BorderRadius.circular(20)),
    child: Column(crossAxisAlignment: CrossAxisAlignment.start, children: [
     Text(s('প্রতিদিন অনুশীলন করুন, লক্ষ্য পূরণ করুন','रोज अभ्यास करें, लक्ष्य हासिल करें'),
       style: const TextStyle(color: Colors.white, fontSize: 20, fontWeight: FontWeight.bold)),
     const SizedBox(height: 8),
     Text(s('SSC, Railway ও Police পরীক্ষার Maths প্রস্তুতি','SSC, Railway और Police परीक्षाओं की गणित तैयारी'),
       style: const TextStyle(color: Colors.white70)),
     const SizedBox(height: 14),
     DropdownButtonFormField<String>(value: exam, dropdownColor: Colors.white,
      decoration: InputDecoration(filled: true, fillColor: Colors.white, labelText: s('পরীক্ষা নির্বাচন','परीक्षा चुनें'),
       border: OutlineInputBorder(borderRadius: BorderRadius.circular(12))),
      items: ['SSC GD','SSC CGL','Railway','RPF','Police'].map((e)=>DropdownMenuItem(value:e,child:Text(e))).toList(),
      onChanged:(v)=>setState(()=>exam=v ?? exam)),
    ])),
   const SizedBox(height: 14),
   Row(children: [
    Expanded(child: _stat(s('মোট কুইজ','कुल क्विज़'), '$attempts', Icons.quiz)),
    const SizedBox(width: 10),
    Expanded(child: _stat(s('সেরা স্কোর','सर्वश्रेष्ठ स्कोर'), '$best/10', Icons.emoji_events)),
   ]),
   const SizedBox(height: 20),
   Text(s('শেখা ও অনুশীলন','सीखें और अभ्यास करें'), style: const TextStyle(fontSize: 19,fontWeight: FontWeight.bold,color: navy)),
   const SizedBox(height: 8),
   _tile(context, Icons.menu_book, s('অধ্যায়ভিত্তিক নোট','अध्यायवार नोट्स'), s('সূত্র, নিয়ম ও উদাহরণ','सूत्र, नियम और उदाहरण'),
    ()=>Navigator.push(context,MaterialPageRoute(builder:(_)=>TopicsScreen(hindi:h)))),
   _tile(context, Icons.bolt, s('দৈনিক Practice Quiz','दैनिक अभ्यास क्विज़'), s('১০টি MCQ ও ব্যাখ্যা','10 MCQ और व्याख्या'),
    ()=>Navigator.push(context,MaterialPageRoute(builder:(_)=>QuizScreen(hindi:h,prefs:widget.prefs)))),
   _tile(context, Icons.bookmark, s('ভুল প্রশ্ন Revision','गलत प्रश्न दोहराएँ'), s('ভুল উত্তর দেওয়া প্রশ্ন আবার দেখুন','गलत उत्तर वाले प्रश्न फिर देखें'),
    ()=>Navigator.push(context,MaterialPageRoute(builder:(_)=>WrongScreen(hindi:h,prefs:widget.prefs)))),
   _tile(context, Icons.insights, s('আমার Progress','मेरी प्रगति'), s('কুইজের সংখ্যা ও সেরা স্কোর','क्विज़ संख्या और सर्वश्रेष्ठ स्कोर'),
    ()=>Navigator.push(context,MaterialPageRoute(builder:(_)=>ProgressScreen(hindi:h,prefs:widget.prefs)))),
   const SizedBox(height: 12),
   Text(s('বিষয়সমূহ','विषय'), style: const TextStyle(fontSize:18,fontWeight:FontWeight.bold,color:navy)),
   const SizedBox(height: 8),
   Wrap(spacing:7,runSpacing:7,children: ['Arithmetic','Number System','Algebra','Geometry','Mensuration'].map((e)=>Chip(label:Text(e))).toList()),
   const SizedBox(height: 14),
   Text(s('এই সংস্করণের প্রশ্নগুলি নমুনা। প্রকৃত PYQ বলে চিহ্নিত নয়।','इस संस्करण के प्रश्न नमूने हैं, इन्हें वास्तविक PYQ नहीं कहा गया है।'),
    style: const TextStyle(fontSize:12,color:Colors.black54)),
  ]),
 );
 Widget _stat(String title,String value,IconData icon)=>Container(padding:const EdgeInsets.all(13),
  decoration:BoxDecoration(color:Colors.white,borderRadius:BorderRadius.circular(15)),
  child:Row(children:[Icon(icon,color:blue),const SizedBox(width:8),Expanded(child:Column(crossAxisAlignment:CrossAxisAlignment.start,children:[
   Text(value,style:const TextStyle(fontSize:18,fontWeight:FontWeight.bold,color:navy)),Text(title,style:const TextStyle(fontSize:11,color:Colors.black54))
  ]))]));
 Widget _tile(BuildContext c,IconData icon,String title,String sub,VoidCallback tap)=>Card(elevation:0,margin:const EdgeInsets.only(bottom:8),
  child:ListTile(leading:CircleAvatar(backgroundColor:blue.withOpacity(.1),child:Icon(icon,color:blue)),title:Text(title,style:const TextStyle(fontWeight:FontWeight.bold)),
   subtitle:Text(sub),trailing:const Icon(Icons.chevron_right),onTap:tap));
}

class TopicsScreen extends StatelessWidget {
 final bool hindi;
 const TopicsScreen({super.key,required this.hindi});
 @override
 Widget build(BuildContext context)=>Scaffold(appBar:AppBar(title:Text(hindi?'अध्यायवार नोट्स':'অধ্যায়ভিত্তিক নোট')),
  body:ListView.builder(padding:const EdgeInsets.all(12),itemCount:topicData.length,itemBuilder:(c,i){
   final t=topicData[i]; return Card(elevation:0,child:ListTile(
    leading:CircleAvatar(backgroundColor:blue.withOpacity(.1),child:Text('${i+1}')),
    title:Text(hindi?t.hi:t.bn,style:const TextStyle(fontWeight:FontWeight.w600)),
    subtitle:Text(t.en),trailing:const Icon(Icons.chevron_right),
    onTap:()=>Navigator.push(context,MaterialPageRoute(builder:(_)=>TopicDetailScreen(topic:t,hindi:hindi))),
   ));
  }));
}
class TopicDetailScreen extends StatelessWidget {
 final Topic topic; final bool hindi;
 const TopicDetailScreen({super.key,required this.topic,required this.hindi});
 @override
 Widget build(BuildContext context){
  final sections=hindi?['अवधारणा','महत्वपूर्ण सूत्र','उदाहरण']:['মূল ধারণা','গুরুত্বপূর্ণ সূত্র','উদাহরণ'];
  final values=[topic.intro(hindi),topic.formula(hindi),topic.example(hindi)];
  return Scaffold(appBar:AppBar(title:Text(topic.title(hindi))),body:ListView(padding:const EdgeInsets.all(16),children:[
   Text(topic.en,style:const TextStyle(fontSize:23,fontWeight:FontWeight.bold,color:navy)),
   const SizedBox(height:12),
   for(int i=0;i<sections.length;i++) Card(elevation:0,child:Padding(padding:const EdgeInsets.all(16),child:Column(crossAxisAlignment:CrossAxisAlignment.start,children:[
    Text(sections[i],style:const TextStyle(fontWeight:FontWeight.bold,fontSize:17,color:blue)),
    const SizedBox(height:8),Text(values[i],style:const TextStyle(fontSize:16,height:1.5)),
   ]))),
   Text(hindi?'नोट: यह मूलभूत अध्ययन सामग्री है।':'নোট: এটি প্রাথমিক শিক্ষণীয় উপকরণ।',style:const TextStyle(color:Colors.black54,fontSize:12)),
  ]));
 }
}

class QuizScreen extends StatefulWidget {
 final bool hindi; final SharedPreferences prefs;
 const QuizScreen({super.key,required this.hindi,required this.prefs});
 @override
 State<QuizScreen> createState()=>_QuizScreenState();
}
class _QuizScreenState extends State<QuizScreen>{
 int index=0,score=0; int? selected; bool submitted=false; final Set<int> wrong={};
 bool get h=>widget.hindi;
 @override
 Widget build(BuildContext context){
  if(index>=questionBank.length) return _result();
  final q=questionBank[index]; final options=h?q.hiOptions:q.bnOptions;
  return Scaffold(appBar:AppBar(title:Text(h?'अभ्यास क्विज़':'Practice Quiz')),
   body:Padding(padding:const EdgeInsets.all(18),child:Column(crossAxisAlignment:CrossAxisAlignment.stretch,children:[
    Row(mainAxisAlignment:MainAxisAlignment.spaceBetween,children:[Text('${index+1}/${questionBank.length}'),Text('${h?'स्कोर':'স্কোর'}: $score')]),
    const SizedBox(height:8),LinearProgressIndicator(value:(index+1)/questionBank.length),
    const SizedBox(height:24),Text(h?q.hi:q.bn,style:const TextStyle(fontSize:21,fontWeight:FontWeight.bold,color:navy)),
    const SizedBox(height:16),
    ...List.generate(options.length,(i)=>Card(elevation:0,color:submitted&&i==q.answer?Colors.green.shade50:null,
     child:RadioListTile<int>(value:i,groupValue:selected,title:Text(options[i]),onChanged:submitted?null:(v)=>setState(()=>selected=v)))),
    if(submitted)Container(padding:const EdgeInsets.all(12),decoration:BoxDecoration(color:Colors.green.shade50,borderRadius:BorderRadius.circular(12)),
     child:Text(h?q.explanationHi:q.explanationBn,style:const TextStyle(height:1.4))),
    const Spacer(),
    FilledButton(onPressed:selected==null?null:(){
     if(!submitted){setState(()=>submitted=true);if(selected==q.answer){score++;}else{wrong.add(index);}}
     else{setState(() { index++; selected = null; submitted = false; });}
    },child:Text(submitted?(index==questionBank.length-1?(h?'परिणाम देखें':'ফলাফল দেখুন'):(h?'अगला प्रश्न':'পরবর্তী প্রশ্ন')):(h?'उत्तर जाँचें':'উত্তর জমা দিন'))),
   ])));
 }
 Widget _result(){
  return Scaffold(appBar:AppBar(title:Text(h?'परिणाम':'ফলাফল')),body:Center(child:Padding(padding:const EdgeInsets.all(24),child:Column(mainAxisSize:MainAxisSize.min,children:[
   const Icon(Icons.emoji_events,size:70,color:Colors.orange),
   Text(h?'आपका स्कोर':'আপনার স্কোর',style:const TextStyle(fontSize:22,fontWeight:FontWeight.bold)),
   Text('$score / ${questionBank.length}',style:const TextStyle(fontSize:32,fontWeight:FontWeight.bold,color:navy)),
   const SizedBox(height:12),Text(h?'गलत उत्तर: ${wrong.length}':'ভুল উত্তর: ${wrong.length}'),
   const SizedBox(height:18),FilledButton(onPressed:()async{
    final a=(widget.prefs.getInt('attempts')??0)+1;
    final b=widget.prefs.getInt('best')??0;
    await widget.prefs.setInt('attempts',a);
    if(score>b)await widget.prefs.setInt('best',score);
    final old=widget.prefs.getStringList('wrong')??[];
    final merged={...old,...wrong.map((i)=>'$i')}.toList();
    await widget.prefs.setStringList('wrong',merged);
    if(context.mounted)Navigator.pop(context);
   },child:Text(h?'होम पर जाएँ':'হোমে ফিরে যান')),
  ]))));
 }
}

class WrongScreen extends StatelessWidget {
 final bool hindi; final SharedPreferences prefs;
 const WrongScreen({super.key,required this.hindi,required this.prefs});
 @override
 Widget build(BuildContext context){
  final ids=(prefs.getStringList('wrong')??[]).map(int.tryParse).whereType<int>().toList();
  return Scaffold(appBar:AppBar(title:Text(hindi?'गलत प्रश्न':'ভুল প্রশ্ন Revision')),
   body:ids.isEmpty?Center(child:Text(hindi?'अभी कोई गलत प्रश्न नहीं।':'এখনও কোনো ভুল প্রশ্ন নেই।')):
   ListView.builder(itemCount:ids.length,itemBuilder:(c,i){final q=questionBank[ids[i]];return Card(elevation:0,margin:const EdgeInsets.all(8),child:ListTile(
    title:Text(hindi?q.hi:q.bn),subtitle:Text(hindi?q.explanationHi:q.explanationBn)));}));
 }
}
class ProgressScreen extends StatelessWidget {
 final bool hindi; final SharedPreferences prefs;
 const ProgressScreen({super.key,required this.hindi,required this.prefs});
 @override
 Widget build(BuildContext context){
  final attempts=prefs.getInt('attempts')??0; final best=prefs.getInt('best')??0;
  final wrong=(prefs.getStringList('wrong')??[]).length;
  return Scaffold(appBar:AppBar(title:Text(hindi?'मेरी प्रगति':'আমার Progress')),
   body:ListView(padding:const EdgeInsets.all(16),children:[
    _metric(hindi?'कुल क्विज़':'মোট কুইজ','$attempts',Icons.quiz),
    _metric(hindi?'सर्वश्रेष्ठ स्कोर':'সেরা স্কোর','$best / 10',Icons.emoji_events),
    _metric(hindi?'गलत प्रश्न':'ভুল প্রশ্ন','$wrong',Icons.replay),
    const SizedBox(height:12),
    Text(hindi?'आपका डेटा इसी डिवाइस में सेव होता है।':'আপনার তথ্য এই ডিভাইসেই সংরক্ষিত থাকে।',
      style:const TextStyle(color:Colors.black54)),
   ]));
 }
 Widget _metric(String title,String value,IconData icon)=>Card(elevation:0,child:ListTile(leading:Icon(icon,color:blue,size:30),title:Text(title),trailing:Text(value,style:const TextStyle(fontWeight:FontWeight.bold,fontSize:18))));
}
