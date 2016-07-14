# Welcome to the Make a Game    wiki!

[Brackeys Video Course](https://www.youtube.com/watch?v=g5QFW12utdU)


Am using unity 5.3.5, windows 10, to make a game.

But this code not working as it should.

I used c# and Js in the same maybe that is the conflict but I didn't get any errors.

So I have no idea what is wrong.


`#pragma strict

var rotationSpeed = 100;

var jumpHeight = 8;

private var isFalling = false;

function Update ()

{
	//Handle ball rotation.

	var rotation : float = Input.GetAxis ("Horizontal") * rotationSpeed;

	rotation *= Time.deltaTime;

	GetComponent.<Rigidbody>().AddRelativeTorque (Vector3.back * rotation);
	
	if (Input.GetKeyDown(KeyCode.W) && isFalling == false)

	{
		GetComponent.<Rigidbody>().velocity.y = jumpHeight;

	}

	isFalling = true;

}

function OnCollisionStay ()

{

	isFalling = false;

}
`