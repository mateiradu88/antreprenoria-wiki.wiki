# Compatible Mentors

This is a dynamic page that will change after a mentee completes the quiz. It will show the mentors that are compatible with him and the mentee will be able to sendan aplication to 5 of them. This page is still in the works. Here we present the curret progress and the final result we want to achieve. We plan to introduce a compatibility metric, along with a couple of quality of life improvements.

![Compatible Mentors progress](./images/Compatible_Mentors_prog.jpg)

The current progress done on the page

![Compatible Mentors final](./images/Compatible_Mentors_final.jpg)

The planned result

## Initialisations and Head

```dart
import 'package:flutter/cupertino.dart';
import "package:flutter/material.dart";
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'package:http/http.dart' as http;
import "package:antreprenoria/mentee/menteeOnboarding/detailsMentor.dart";
import 'package:cloud_firestore/cloud_firestore.dart';

class compatibleMentors extends StatefulWidget {

  @override
  State<StatefulWidget> createState() => new _State();
}

final firestoreInstance = FirebaseFirestore.instance;
List < bool > CheckedItems;

class _State extends State<compatibleMentors> {

  initState() {
    super.initState();

    firestoreInstance.collection("Mentors").get().then((querySnapshot) {

      querySnapshot.docs.forEach((result) {
        //print(result.data()['Nume']);
      });


    });
  }
```

## Page Body

This is where the page body starts.

The elements, ordered by the way they appear in the code are:

- [Header](#header)
  - [Back button](#back-button)
  - [Page title](#page-title)
  - [User instruction](#user-instruction)
  - [Get started button](#get-started-button)
- [Content](#content)
  - [Compatible Mentors FutureBuilder](#compatible-mentors-futurebuilder)

## Header

```dart
  @override
  Widget build(BuildContext context) {


    ///SCREEN SIZE INITIALISATIONS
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

### Back button

```dart
Container(     /////THE BACK BUTTON
  margin: EdgeInsets.only(top:10, left:0),
  alignment: Alignment.centerLeft,
  child: IconButton(
    color: Color(0xff6c7a8b),
    icon: Icon(Icons.arrow_back_ios),
    onPressed:(){
      Navigator.pop(context);
    },
  ),
),
```

### Page title

```dart
Container(     ///THE TITLE OF THE PAGE
  alignment: Alignment.centerLeft,
  margin: EdgeInsets.only(top:0, left:50),
  child: RichText(
    text: TextSpan(
      text: 'Mentori compatibili',
      style: TextStyle(
        color: Colors.white,
        fontSize: 26,
        fontWeight: FontWeight.w300,),
    ),
  ),
),
Container(
    margin: EdgeInsets.only(left: 0, right: 0,top:10),
    child: Divider(
      color: Color(0xff2e4259),
      height: 5,
      thickness: 1,
    )
),
```

### User instruction

```dart
Container(
  alignment: Alignment.centerLeft,
  margin: EdgeInsets.only(top:10, left:50),
  child: RichText(
    text: TextSpan(
      text: 'Trimite aplicatia ta catre 5 mentori preferati!',
      style: TextStyle(
        color: Color(0xff6c7a8b),
        fontSize: 22,
        fontWeight: FontWeight.w300,),
    ),
  ),
),
```

### Get started button

```dart
        Container(
          alignment: Alignment.centerRight,
          margin: EdgeInsets.only(top:15,right:20),
          child: Text('SA INCEPEM!  ',style: TextStyle(
              color: Color(0xff2f80ed),
              fontWeight: FontWeight.w600,
              fontSize: 18),
          )
        ),
      ],
    ),
  ),
),
///////END OF HEARDER
```

## Content

### Compatible Mentors FutureBuilder

```dart
                Flexible(
                  child: Container(
                      margin: EdgeInsets.only(top: 10, left: 10, right: 10),
                      child: FutureBuilder(
                          future: firestoreInstance.collection("Mentors").get(),
                          builder: (context, AsyncSnapshot <QuerySnapshot> snapshot) {
                            List lists = [];

                            if (snapshot.hasData) {
                              lists.clear();

                              lists = snapshot.data.docs;

                              if (CheckedItems == null) {
                                CheckedItems = List.filled(lists.length, false);
                              }

                              return ListView.builder(
                                  padding: EdgeInsets.zero,
                                  shrinkWrap: true,
                                  itemCount: lists.length,
                                  itemBuilder: (BuildContext context, int index) {
                                    return new Card(
                                      child: new Container(
                                        padding: new EdgeInsets.all(10.0),
                                        child: Column(
                                          children: <Widget>[
                                            new CheckboxListTile(
                                              activeColor: Colors.red,
                                              dense: true,
                                              title: Container(
                                                alignment: Alignment.centerLeft,
                                                child: FlatButton(
                                                  padding: EdgeInsets.zero,
                                                  onPressed: (){
                                                    Navigator.push(
                                                    context,
                                                    MaterialPageRoute(
                                                      builder: (context) => detailsMentor(),
                                                    ));;
                                                  },
                                                  child: Text(
                                                    snapshot.data.docs[index].data()['Nume'],
                                                    style: TextStyle(
                                                        fontSize: 20,
                                                        fontWeight: FontWeight.w400,
                                                        letterSpacing: 0.5),
                                                  ),
                                                ),
                                              ),
                                              subtitle: new Text(
                                                "CEO @ ",
                                                style: TextStyle(
                                                    fontSize: 16,
                                                    color: Colors.grey,
                                                    fontWeight: FontWeight.w400,
                                                    letterSpacing: 0.5),
                                              ),
                                              value: CheckedItems[index],

                                              onChanged: (bool val) {
                                                setState(() {
                                                  CheckedItems[index] = val;
                                                  print(CheckedItems);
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
                          })),
                ),
              ],
            )),



    );
  }
}
```
