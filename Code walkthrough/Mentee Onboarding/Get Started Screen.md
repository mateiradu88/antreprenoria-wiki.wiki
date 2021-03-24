# Get Started Screen

This page represents a short brief for the mentee looking to fiond a mentor, this is how the mentees enter the quiz that pairs them with appropriate mentors.

It is made up of 3 elements spaced out using 3 SizedBox elements with fixed and relative sizes.  

![Get started page](./images/Get_started.jpg)

```dart
import "package:flutter/material.dart";
import "package:antreprenoria/mentee/menteeOnboarding/question1.dart";

class getStartedMentee extends StatefulWidget {

  @override
  State<StatefulWidget> createState() => new _State();
}

class _State extends State<getStartedMentee> {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
        backgroundColor: Color(0xff0a213d),
        body: Container(
            padding: EdgeInsets.all(10),
            child: Column(
              children: <Widget>[
                SizedBox(height: MediaQuery.of(context).size.height*0.2,),  //// SPACER
                Container(                                ////////////////////// Displays "Mentor finder" prompt
                    child: Column( 
                      children: [
                        Text('Mentor finder',style: TextStyle(
                            color: Colors.white,
                            fontWeight: FontWeight.w500,
                            fontSize: 28),
                        ),
                      ],
                    ),),
                SizedBox(height: 100,), /////////////////////////////////////// SPACER
                Container(                               ////////////////////// Displays short brief
                  child: Column(
                    children: [
                      Text('Urmeaza 7 intrebari care te ajuta',style: TextStyle(
                          color: Colors.white,
                          fontWeight: FontWeight.w300,
                          fontSize: 20),
                      ),
                      Text('sa gasesti mentorul potrivit',style: TextStyle(
                          color: Colors.white,
                          fontWeight: FontWeight.w300,
                          fontSize: 20),
                      ),
                      Text('pentur obiectivele business-ului tau',style: TextStyle(
                          color: Colors.white,
                          fontWeight: FontWeight.w300,
                          fontSize: 20),
                      ),
                    ],
                  ),),
                SizedBox(height: MediaQuery.of(context).size.height*0.4,), /// SPACER (needs to be fixed on smaller screens eg. Nexus 5)
                Container(                                        //////////// Simple Flat button that starts the quiz
                  margin: EdgeInsets.only(left: 180),
                  child: FlatButton(
                    onPressed: () {

                      Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) => question1(),
                          ));
                    },
                    child:
                      Row(
                        children: [
                          Text('SA INCEPEM!  ',style: TextStyle(
                              color: Color(0xff2f80ed),
                              fontWeight: FontWeight.w600,
                              fontSize: 18),
                          ),
                          Icon(Icons.arrow_forward_ios, color:Color(0xff2f80ed) ,),
                        ],
                      ),
                  ),

                ),
              ],
            )));
  }
}
```
