Happy to announce that [Termpose](https://github.com/makoConstruct/termpose) is at a stage where I can recommend it to people as a fairly joyous thing to use, so long as you're a Scala dev. I have ported the parser to [like 5 other languages](https://github.com/makoConstruct/termpose#user-content-platform-support), but those APIs only provide you with String => Term functionality. In this article, I'll be explaining the FileStream|File|String|Term => T functionality, that takes a term(or a term source) checks that it conforms to a specified representation of a T, then gives you a result of that type. Generally, serialization frameworks which don't have a dsl for this kind of thing are pretty excruciating to work with.
( If you're interested in helping to flesh these APIs out onto any of those other platforms, let's chat https://gitter.im/makoConstruct/termpose )

###What actually is Termpose
[Termpose](https://github.com/makoConstruct/termpose) is an extremely flexible markup language. Termpose takes the flexibility and regular semantics of S-Expressions and drops most of the parentheses, which also makes it an extremely pretty, minimal markup language. If you ever felt like S-Expressions had too many parens, to the point that they were noise, it turns out you were right to. If your parser pays any attention to the information you were encoding with your indentation, most of those parens can simply be dropped without anything being lost.


###Begin Tutorial
A simple example:
```scala
Termpose.parse("""

production_spire_A
	drone
		name mary shmidt
		projected_expiry 2032
		caste accounting
	drone
		name harry jordan
		projected_expiry 2067
		caste sales
	drone name(clarice wilkins) projected_expiry:2080 caste:advertising
	(drone  (name "jarae" "hillfolk")  (projected_expiry "2075")  (caste "web development"))

""").toString

>Success((production_spire_A (drone (name mary shmidt) (projected_expiry 2032) (caste accounting)) (drone (name harry jordan) (projected_expiry 2067) (caste sales)) (drone (name clarice wilkins) (projected_expiry 2080) (caste marketing)) (drone (name jarae hillfolk) (projected_expiry 2075) (caste "web development"))))
```

The Termpose.parse method returns a Try[Term]. The term data structure is quite manageable. Each Term is either a Seqs or Stri, Seqs contains a nested sequence of terms, and Stri contain just a string. However, a lot of the time you're going to wish you could just tell Termpose to type check a structure of Terms and give you a strongly typed data structure of the stated type, so that you don't have to bother leafing through primitive S-Expression deserializations yourself and check for super banal requirements by hand. Well ya can.

Let's try an example where we type termpose into a `Map[Int, Seq[Boolean]]` for some reason.

```termpose
file.terms:

11 (true)
2 (false)
3 (true false)
5
4 ()
hammersmith (eighty eighty)
```

```scala
import Termpose.{TypingSuccess, TypingFailure}
{
	import Termpose.dsl._
	map(int, seq(bool))
}.checkFile("file.terms") match {
	case TypingSuccess(misbs:Map[Int,Seq[Boolean]])=> println(misbs(11)(0)) //prints `true` :DD
	case tf:TypingFailure=> //or at least, it would have printed `true`, if it wern't for lines 4 and 6, which are of course type errors according to the typer we composed
		println(tf.toString) //prints`
		//line:4 column:0. this needs to be a (int list(bool)) pair, but it's a leaf term
		//line:6 column:0. this needs to be a int
		//line:6 column:12. this needs to be a bool
		//line:6 column:18. this needs to be a bool
}
```

As you can see, the typer tries to report every error it can. Rather than just hurling an inscrutable exception on arriving at the first one, which is assuredly the way a programmer would implement their type checking, in a shameful fit of laziness and despair, if they didn't have Typer combinators.

I do plan to introduce macros for automatically constructing all manner of Typers for user-defined types, as well as macros for combining parsing results via functions, at which point the termpose dsl will be 100% alright.

Till then, Sincerely, [Mako](http://aboutmako.makopool.com/)

