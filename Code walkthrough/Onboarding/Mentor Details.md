# Mentor details

This is a dynamic page that will change after a mentee completes the quiz. It will show the mentors that are compatible with him and the mentee will be able to sendan aplication to 5 of them. This page is still in the works. Here we present the curret progress and the final result we want to achieve. We plan to introduce a compatibility metric, along with a couple of quality of life improvements.

![Mentor details progress](./images/Mentor_details_prog.jpg)

The current progress done on the page

![Mentor details final](./images/Mentor_details_final.jpg)

The planned result

## Initialisations and Head

```dart
import 'package:flutter/cupertino.dart';
import "package:flutter/material.dart";
import 'dart:async';
import 'dart:convert';
import 'dart:io';
import 'package:http/http.dart' as http;
import 'package:cloud_firestore/cloud_firestore.dart';

class detailsMentor extends StatefulWidget {

  @override
  State<StatefulWidget> createState() => new _State();
}

List < bool > CheckedItems;
final firestoreInstance = FirebaseFirestore.instance;

class _State extends State<detailsMentor> {



  initState() {
    super.initState();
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
                  color: Color(0xffddeafc),
                  child: Container(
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
                          Container(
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

```dart
                          ///Detalii mentor header
                          Column(
                            children: [
                              Container(
                                child: RichText(
                                  text: TextSpan(
                                    text: 'Nume Mentor',
                                    style: TextStyle(
                                      color: Colors.white,
                                      fontSize: 26,
                                      fontWeight: FontWeight.w400,),
                                  ),
                                ),
                              ),
                              Container(
                                margin: EdgeInsets.only(top:5),
                                child: RichText(
                                  text: TextSpan(
                                    text: 'Founder @ Companie',
                                    style: TextStyle(
                                      color: Colors.white,
                                      fontSize: 20,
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
                              Container(
                                margin: EdgeInsets.only(top:10,left:20, right:20),
                                child: RichText(
                                  text: TextSpan(
                                    text: 'Descrierea mentorului va fi scrisa aici pe cateva randuri succint',
                                    style: TextStyle(
                                      color: Color(0xff6c7a8b),
                                      fontSize: 16,
                                      fontWeight: FontWeight.w300,),
                                  ),
                                ),
                              ),

                            ],
                          ),



                        ],
                      ),
                    ),
                  ),
                ),
                ///END OF HEADER
```

```dart
                Container(
                  color: Color(0xffddeafc),
                  height: 40,
                  padding: EdgeInsets.only(left:20, top:10),
                  alignment: Alignment.centerLeft,
                  child: Text(
                    "Domenii de expertiza",
                    style: TextStyle(
                        color: Colors.black,
                        fontSize: 18,
                        fontWeight: FontWeight.w500,
                        letterSpacing: 0.5),
                  ),
                ),
                Container(
                    color: Color(0xffddeafc),
                    height: 60,
                  // height: MediaQuery.of(context).size.height - 20,
                    padding: EdgeInsets.only(bottom: 10, left: 10, right: 10),
                    child: FutureBuilder(
                        future: firestoreInstance.collection("test").doc("testul").get().then((DocumentSnapshot documentSnapshot) {

                          return documentSnapshot.data();


                        }),
                        builder: (context, snapshot) {
                          List lists = [];
                          if (snapshot.hasData) {
                            lists.clear();


                            Map < dynamic, dynamic > values = snapshot.data;
                            values.forEach((key, values) {
                              print(values);
                              lists.add(values);

                            });
                            if (CheckedItems == null) {
                              CheckedItems = List.filled(lists.length, false);
                            }

                            return ListView.builder(
                                scrollDirection: Axis.horizontal,
                                padding: EdgeInsets.zero,
                                shrinkWrap: true,
                                itemCount: lists.length,
                                itemBuilder: (BuildContext context, int index) {
                                  return Container(
                                    decoration: BoxDecoration(borderRadius: BorderRadius.all(Radius.circular(20)),color: Color(0xffedf4fd),),
                                    width: 100,
                                    margin: EdgeInsets.all(5),
                                    child: Center(
                                      child: Text(
                                        lists[index].toString(),
                                        style: TextStyle(
                                          color: Color(0xff2f80ed),
                                            fontSize: 16,
                                            fontWeight: FontWeight.w400,
                                            letterSpacing: 0.5),
                                      ),
                                    ),
                                  );
                                });
                          } else
                            return Container();
                        })),
                Flexible(
                  child: Container(
                    // height: MediaQuery.of(context).size.height - 20,

                      child: Center(
                        child: FutureBuilder(
                            future: firestoreInstance.collection("test").doc("testul").get().then((DocumentSnapshot documentSnapshot) {

                              return documentSnapshot.data();


                            }),
                            builder: (context, snapshot) {
                              List lists = [];
                              if (snapshot.hasData) {
                                lists.clear();


                                Map < dynamic, dynamic > values = snapshot.data;
                                values.forEach((key, values) {
                                  print(values);
                                  lists.add(values);

                                });
                                if (CheckedItems == null) {
                                  CheckedItems = List.filled(lists.length, false);
                                }

                                return ListView.builder(
                                    padding: EdgeInsets.zero,
                                    shrinkWrap: true,
                                    itemCount: lists.length,
                                    itemBuilder: (BuildContext context, int index) {
                                      return new Container(
                                        padding: EdgeInsets.only(top:10, bottom:10),
                                        color: index%2==1 ? Color(0xfff3f8ff) : Colors.white,
                                        child: Column(
                                          children: <Widget>[
                                            Container(
                                              margin: EdgeInsets.only(top:10, left:20),
                                              alignment: Alignment.centerLeft,
                                              child: RichText(
                                                text: TextSpan(
                                                  text: 'Informatie profil  ${index}',
                                                  style: TextStyle(
                                                    color: Color(0xff2f80ed),
                                                    fontSize: 16,
                                                    fontWeight: FontWeight.w400,),
                                                ),
                                              ),
                                            ),
                                            Container(
                                              margin: EdgeInsets.only(left:30, right:20, top:5),
                                              child: RichText(
                                                text: TextSpan(
                                                  text: 'Aceasta este informatia corespondenta ${lists[index].toString()}',
                                                  style: TextStyle(
                                                    color: Colors.black54,
                                                    fontSize: 16,
                                                    fontWeight: FontWeight.w400,),
                                                ),
                                              ),
                                            ),
                                          ],
                                        ),
                                      );
                                    });
                              } else
                                return Container();
                            }),
                      )),
                ),



              ],
            )));
  }
}
```
