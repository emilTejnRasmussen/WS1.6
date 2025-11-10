I opgave 1 bruger jeg et breakpoint, så stepper vi ind et par gange og bruger evaluate expression, her ser vi at vi kun får nul ud af .nextInt(maxValue) så vi skal ligge en til da metoden er eksklusiv

I Opgave 2 Sætter vi igen et breakpoint, her sætter vi så en condition på den at hitCount == 3, her ser vi at den selvfølgelig ikke er højere end skibets længde som også er 3, derfor ændrer vi conditionen til hitCount >= BATLLESHIP_LENGTH

I opgave 3 bruger vi et exception breakpoint på ArrayIndexOutOfBounds her ser vi så at der er lagt + 1 til endPoints som vi looper over, hvilket ikke giver mening da vi nulindekserer
