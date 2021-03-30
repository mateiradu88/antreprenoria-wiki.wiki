# Sample question

This page is a sample of the Question pages in the quiz. The mentees and mentors are expected to complete all of the questions to detrmine working compatibility. The data from this form will be then stored using Firestore (Not yet developed).

![Sample question](./images/Sample_question.jpg)

## Initialisations and  Head

```dart
import "package:flutter/material.dart";
import 'package:flutter/material.dart';
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'package:http/http.dart' as http;
import "package:antreprenoria/mentee/menteeOnboarding/question2.dart";
import 'package:cloud_firestore/cloud_firestore.dart';

class question1 extends StatefulWidget {

  @override
  State<StatefulWidget> createState() => new _State();
}

final firestoreInstance = FirebaseFirestore.instance;

class _State extends State<question1> {


  Map<String, bool> map1 = Map(); // THIS WILL STORE A MAP OF THE ANSWERS FILTERED BY THE QUERY FROM THE SEARCH BAR

  List < bool > CheckedItems;  // THIS STORES THE CHECKED CHECKBOXES

  List<String> newDataList = [];
  List<String> lists;         // STORES THE ANSWERS TO BE SHOWN

  FilterList(String value) {  // FILTERS THE LIST WITH THE QUERY FROM THE SEARCHBAR
    setState(() {
      newDataList = lists
          .where((string) => string.toLowerCase().contains(value.toLowerCase()))
          .toList();
    });
  }


  TextEditingController SearchController;

  initState() {
    super.initState();
    SearchController = TextEditingController();
  }
```

## Page Body

This is where the page body starts.

The elements, ordered by the way they appear in the code are:

- [Header](#header)
  - [Progress Bar](#progress-bar)
  - [The Question Statement](#the-question-statement)
  - [Search Box / Nav Bar](#search-bar)
- [Content](#content)
  - [Possible Answers FutureBuilder](#possible-answers-futurebuilder)
  - [Next question button (FAB)](#next-question-button-fab)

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

        /////////// MORE DOTS HERE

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
    ],
  ),
),
///end Progress Dots
```

### The Question Statement

Simple textbox displaying the quetion to be answered by the Mentee.

```dart

///The Question Statement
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
```

### Search bar

When used, the search bar replaces the possible answers with the ones that match the query.

```dart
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
/// END OF HEADER
```

## Content

In this section of the code we have the main content of the page, the possible answers to the quiz the mentee is taking and an interactive Floating Action Button.

### Possible Answers FutureBuilder

This is a Builder widget that displays the list of possible answers as a list of CheckboxListTile components and returns a loading animation until it receives the data.

```dart
Flexible(
  child: Container(
      margin: EdgeInsets.only(top: 10, left: 10, right: 10),
      child: FutureBuilder(
          future: firestoreInstance.collection("MentorQuestions").doc("Question4").get().then((DocumentSnapshot documentSnapshot) {
            return documentSnapshot.data(); ///// GETS DATA FROM FIRESTORE
          }),
          builder: (context, AsyncSnapshot < Map > snapshot) {
            lists = [];
            if (snapshot.hasData) {
              lists.clear();            
              Map < dynamic, dynamic > values = snapshot.data;
              values.forEach((key, values) {
                lists.add(values.toString());   /////STORES THE QUESTIONS FROM FIREBSE INTO THE LIST TO BE SHOWN
              });
              if (CheckedItems == null) {
                values.forEach((key, values) {
                  map1[values.toString()] = false;
                });
                CheckedItems = List.filled(lists.length, false);
                newDataList = lists;
              }
              return new ListView.builder(
                  padding: EdgeInsets.zero,
                  shrinkWrap: true,
                  itemCount: newDataList.length,
                  itemBuilder: (BuildContext context, int index) {
                    return Card(
                      child: new Container(
                        padding: new EdgeInsets.all(10.0),
                        child: Column(
                          children: < Widget > [
                            new CheckboxListTile(
                              controlAffinity: ListTileControlAffinity.leading,
                              activeColor: Colors.red,
                              dense: true,
                              //font change
                              title: new Text(
                                newDataList[index].toString(),
                                style: TextStyle(
                                    fontSize: 18,
                                    fontWeight: FontWeight.w400,
                                    letterSpacing: 0.5),
                              ),
                              value: map1[newDataList[index].toString()],
                              onChanged: (bool val) {
                                setState(() {
                                  map1[newDataList[index].toString()] = val;
                                });
                              },
                            )
                          ],
                        ),
                      ),
                    );
                  });
            }
            return Container(
              height: 60.0,
              child: new Center(child: new CircularProgressIndicator()),
            );
          })),
)
```

### Next question button (FAB)

This is a set of Floating Action buttons used to take you to the next page or to the previous page.

```dart
floatingActionButton: Align(
alignment: Alignment.bottomRight, child: Container(width: MediaQuery.of(
        context)
    .size
    .width *
    .3, child: Row(children: < Widget > [
        Container(
            height: 40.0,
            width: 40.0,
            child:
            FloatingActionButton(
                heroTag: 'next6',
                backgroundColor: Colors.grey,
                onPressed: () {
                    Navigator.pop(context);
                },
                child: Icon(Icons.arrow_back_ios))),
        Container(
            margin: EdgeInsets.only(left: 10),
            height: 60.0,
            width: 60.0,
            child:
            FloatingActionButton(
                heroTag: 'back6',
                backgroundColor: Colors.blue,
                onPressed: () {
                    Navigator.push(
                        context,
                        MaterialPageRoute(
                            builder: (context) => question7(),
                        ));
                },
                tooltip: 'Increment',
                child: Icon(Icons.arrow_forward_ios),
            )),
    ])), ));
```
