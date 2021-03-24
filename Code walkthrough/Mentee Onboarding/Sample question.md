# Sample question

This page is a sample of the Question pages in the quiz. The Mentee is expected to complete all of the questions to get shown a list of compatible mentors. The data from this form is then stored in FireStore.

![Sample question](./images/Sample_question.jpg)

This section of the code is the head and the set up of the server connection.

```dart
import "package:flutter/material.dart";
import 'package:flutter/material.dart';
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'package:http/http.dart' as http;
import "package:antreprenoria/mentee/menteeOnboarding/question2.dart";

class question1 extends StatefulWidget {

  @override
  State<StatefulWidget> createState() => new _State();
}

class _State extends State<question1> {

  List DataListServices;
  bool isInitialized;
  List<bool> CheckedItems;

  Future<String> _fetchServices() async {       /////// THIS SECTION CONNECTS TO THE SERVER ***ASK ALEX FOR MORE DATA***
    final response = await http.get('http://10.0.2.2:5000/api/service');
    DataListServices = json.decode(response.body);
    print(DataListServices);
    print(DataListServices.length);


    if(isInitialized == false)                   ////// THIS INITIALISES THE CheckedItems LIST SO IT WON'T RESET ON SETSTATE
    {
      CheckedItems = List.filled(DataListServices.length, false); 
      isInitialized = true;
    }

    return "Succes";
  }


  initState() {
    super.initState();
    isInitialized = false;
  }

```

This is where the page body starts.

The elements, ordered by the way they appear in the code are:
- Header
  - Progress Bar
  - The Question Statement
  - Search Box / Nav Bar
- Content
  - Next question button (FAB)
  - Possible Answers FutureBuilder

## Header

```dart
  @override
  Widget build(BuildContext context) {


    ///initializari screen sizes
    Size _screenSize = MediaQuery.of(context).size;
    double _screenTopPadding = MediaQuery.of(context).viewPadding.top;

    TextEditingController SearchController = TextEditingController();

    return Scaffold(
        body: Container(
            child: Column(
              children: <Widget>[
                Container(
                  padding: _screenTopPadding < 30.0
                      ? EdgeInsets.fromLTRB(00.0, 10.0, 0.0, 0.0) // FOR OLD PHONES
                      : EdgeInsets.fromLTRB(00.0, 30.0, 0.0, 0.0), // FOR NEWER PHONES
                  width: _screenSize.width,
                  height: _screenTopPadding < 30.0 ? 200.0 : 220.0,  //WITH AND WITHOUT NOTCH

                  decoration: BoxDecoration(
                      color: Color(0xff0a213d),
                      borderRadius:
                      BorderRadius.vertical(bottom: Radius.circular(20))),
                  child: Container(
                    child: Column(
                      children: [
```

### Progress Bar

We chose to implemet this as differently coloured '.'s

```dart
                        ///Progress dots
                        Container(
                          margin: EdgeInsets.only(top: 30, left: 20, right: 20),
                          child: Row(
                            crossAxisAlignment: CrossAxisAlignment.start,
                            children: [
                              Container(
                                margin: EdgeInsets.only(right: 45),
                                child: Container(
                                  width: 10,
                                  height: 10,
                                  decoration: BoxDecoration(
                                    color: Colors.white,
                                    shape: BoxShape.circle,
                                  ),
                                )
                              ),
                              Container(
                                  margin: EdgeInsets.only(right: 45),
                                  child: Container(
                                    width: 10,
                                    height: 10,
                                    decoration: BoxDecoration(
                                      color: Colors.grey,
                                      shape: BoxShape.circle,
                                    ),
                                  )
                              ),
                              Container(
                                  margin: EdgeInsets.only(right: 45),
                                  child: Container(
                                    width: 10,
                                    height: 10,
                                    decoration: BoxDecoration(
                                      color: Colors.grey,
                                      shape: BoxShape.circle,
                                    ),
                                  )
                              ),
                              Container(
                                  margin: EdgeInsets.only(right: 45),
                                  child: Container(
                                    width: 10,
                                    height: 10,
                                    decoration: BoxDecoration(
                                      color: Colors.grey,
                                      shape: BoxShape.circle,
                                    ),
                                  )
                              ),
                              Container(
                                  margin: EdgeInsets.only(right: 45),
                                  child: Container(
                                    width: 10,
                                    height: 10,
                                    decoration: BoxDecoration(
                                      color: Colors.grey,
                                      shape: BoxShape.circle,
                                    ),
                                  )
                              ),
                              Container(
                                  margin: EdgeInsets.only(right: 45),
                                  child: Container(
                                    width: 10,
                                    height: 10,
                                    decoration: BoxDecoration(
                                      color: Colors.grey,
                                      shape: BoxShape.circle,
                                    ),
                                  )
                              ),
                              Container(
                                  margin: EdgeInsets.only(right: 0),
                                  child: Container(
                                    width: 10,
                                    height: 10,
                                    decoration: BoxDecoration(
                                      color: Colors.grey,
                                      shape: BoxShape.circle,
                                    ),
                                  )
                              ),
                            ],
                          ),
                        ),
                        ///end Progress Dots
```

```dart

                        ///Intrebarea
                        Container(
                          margin: EdgeInsets.only(top:30),
                          child: RichText(
                            text: TextSpan(
                              text: 'In ce',
                              style: TextStyle(
                                color: Colors.white,
                                fontSize: 20,
                                fontWeight: FontWeight.w400,),
                              children: <TextSpan>[
                                TextSpan(
                                    text: ' industrie ',
                                    style: TextStyle(color: Color(0xff2f80ed))),
                                TextSpan(
                                    text: 'este afacerea ta?',
                                    style: TextStyle(color: Colors.white)),
                              ],
                            ),
                          ),
                        ),

                        ///search bar
                        Container(
                          margin: EdgeInsets.all(20),
                          height: 50,
                          child: Theme(
                            data: new ThemeData(
                              primaryColor: Colors.white,
                            ),
                            child: TextField(
                              style: TextStyle(color: Colors.white),
                              cursorColor: Colors.white,
                              controller: SearchController,
                              decoration: InputDecoration(
                                suffixIcon: IconButton(
                                  onPressed: () => print('a'),
                                  icon: Icon(Icons.search, color: Colors.white,),
                                ),
                                focusedBorder: const OutlineInputBorder(
                                  borderSide: const BorderSide(color: Colors.white, width: 2.0),
                                ),
                                enabledBorder: const OutlineInputBorder(
                                  borderSide: const BorderSide(color: Colors.white, width: 2.0),
                                ),
                                hintText: 'Cautare',
                                hintStyle: TextStyle(color: Colors.grey),

                              ),
                            ),
                          ),
                        ),
                      ],
                    ),
                  ),
                ),
                ///s a terminat headerul
                ///
                SizedBox(height: 10,),
                FlatButton(
                  child: Text(
                    'Next pg',
                    style: TextStyle(
                        color: const Color(0xffff3737),
                        fontWeight: FontWeight.w500,
                        fontSize: 20),

                  ),
                  onPressed: () {
                    print(_screenTopPadding);

                    Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) => question2(),
                        ));
                  },
                ),
                SizedBox(height: 10,),
                Flexible(
                  child: Container(
                    // height: MediaQuery.of(context).size.height - 20,
                      margin: EdgeInsets.only(top: 10, left: 10, right: 10),
                      child: Center(
                        child: FutureBuilder(
                           future: _fetchServices(),
                            builder: (context, snapshot) {
                              if (snapshot.hasData) {
                                return ListView.builder(
                                    padding: EdgeInsets.zero,
                                    shrinkWrap: true,
                                     itemCount: DataListServices.length,
                                    itemBuilder: (BuildContext context, int index) {
                                      return new Card(
                                        child: new Container(
                                          padding: new EdgeInsets.all(10.0),
                                          child: Column(
                                            children: <Widget>[
                                              new CheckboxListTile(
                                                activeColor: Colors.red,
                                                dense: true,
                                                //font change
                                                title: new Text(
                                                  DataListServices[index]['ServiceName'],

                                                  style: TextStyle(
                                                      fontSize: 18,
                                                      fontWeight: FontWeight.w400,
                                                      letterSpacing: 0.5),
                                                ),
                                                 value: CheckedItems[index],

                                                 onChanged: (bool val) {
                                                   setState(() {
                                                     CheckedItems[index] = val;
                                                   });
                                                 },
                                              )
                                            ],
                                          ),
                                        ),
                                      );
                                    });
                              } else
                                return Container();
                            }),
                      )),
                )



              ],
            )));
  }
}
```
