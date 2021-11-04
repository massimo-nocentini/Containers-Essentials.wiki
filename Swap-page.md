```smalltalk
printDuration: aDuration on: aStream scales: scales

	| ns i scale |
	ns := aDuration asNanoSeconds.
	
	[ i := 1 ]
		for: [ 
			i <= scales size and: [ 
				| s |
				s := scales at: i.
				(ns quo: s key) isZero ] ]
		do: [  ]
		then: [ i := i + 1 ].

	i := i min: scales size.
	scale := scales at: i.

	aStream
		nextPutAll: (ns / scale key) asFloat asString;
		nextPutAll: ' ';
		nextPutAll: scale value
```