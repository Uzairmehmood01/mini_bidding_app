import 'package:flutter/material.dart';

void main() {
runApp(MyApp());
}

class MyApp extends StatelessWidget {
@override
Widget build(BuildContext context) {
return MaterialApp(
title: 'Bidding App',
theme: ThemeData(
primarySwatch: Colors.blue,
),
home: MaximumBid(),
);
}
}

class MaximumBid extends StatefulWidget {
@override
_MaximumBidState createState() => _MaximumBidState();
}

class _MaximumBidState extends State<MaximumBid> {
// Define the initial maximum bid and minimum bid
double _currentBid = 5.0;
final double _minBid = 5.0; // Set minimum bid to 5 dollars

// Method to increase the bid
void _increaseBid() {
setState(() {
_currentBid += 5.0; // Increase the bid by $5
});
}

@override
Widget build(BuildContext context) {
return Scaffold(
appBar: AppBar(
title: Text('Bidding Page'),
),
body: Padding(
padding: const EdgeInsets.all(16.0),
child: Column(
mainAxisAlignment: MainAxisAlignment.center,
crossAxisAlignment: CrossAxisAlignment.center,
children: <Widget>[
// Display the current maximum bid
Text(
'Current Maximum Bid: \$${_currentBid.toStringAsFixed(2)}',
style: TextStyle(fontSize: 24),
),
SizedBox(height: 20), // Space between the bid and the button
// Button to increase the bid
ElevatedButton(
onPressed: _increaseBid,
child: Text('Increase Bid'),
),
],
),
),
);
}
}
