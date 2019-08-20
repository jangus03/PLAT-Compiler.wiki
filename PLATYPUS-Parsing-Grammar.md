Welcome to the PLATYPUS wiki!Original: <program>  -> PLATYPUS {<opt_statements>} 

First set: (<program>) = { KW_T(PLATYPUS) }



Original: <opt_statements> -> <statements> | ε

First set: (<statements>) = { AVID, SVID, KW_T(IF),  KW_T(WHILE), KW_T(READ), KW_T(WRITE), ε }



Original: <statements> -> <statement> | <statements> <statement> 

Rearange: <statements> -> <statements> <statement> | <statement>

Eliminate left recusion:	
<statements> -> <statement> <statements’>
<statements’> -> <statement> <statements’> | ε

First set: 	
(<statements>) = { AVID, SVID, KW_T(IF),  KW_T(WHILE), KW_T(READ), KW_T(WRITE) }
(<statements’>) = { AVID, SVID, KW_T(IF), KW_T(WHILE), KW_T(READ), KW_T(WRITE), ε }



Original: <statement> ->
  	<assignment statement>
| <selection statement>
| <iteration statement>
 		| <input statement>
| <output statement>

First set: 	
(<statement>) = { AVID,SVID, KW_T(IF), KW_T(WHILE), KW_T(READ), KW_T(WRITE) }



Original: <assignment statement> -> <assignment expression>;

First set: (<assignment statement>) = { AVID,SVID }




Original: < assignment expression> -> 
  AVID = <arithmetic expression>
| SVID = <string expression>

First set: (< assignment expression>) = { AVID,SVID }



Original: <selection statement> ->
  	IF <pre-condition>  (<conditional expression>) THEN { <opt_statements> }
  	ELSE { <opt_statements> } ;

First set: (<selection statement>) = { KW_T(IF) }



Original: <iteration statement> ->
          		WHILE <pre-condition> (<conditional expression>)
          		REPEAT { <statements> };

First set: (<iteration statement>) = { KW_T(WHILE) }



Original: <pre-condition> ->TRUE | FALSE

First set: (<pre-condition>) = { KW_T(TRUE), KW_T(FALSE) }



Original: <input statement> -> READ (<variable list>);

First set: (<input statement>) =  { KW_T(READ) }



Original: <variable list> -> <variable identifier> | <variable list>,<variable identifier>
 

Rearange:  <variable list> -> <variable list>,<variable identifier> | <variable identifier>

Elminate left recusion:	
<variable list> -> <variable identifier> <variable list’>
	<variable list‘> -> ,<variable identifier> <variable list’> | ε

First set: 	(<variable list> = { AVID_T, SVID_T }
		(<variable list’>) = { COM_T , ε }

Original: <output statement> -> WRITE (<output list>);

First set: (<output statement>) = { KW_T(WRITE) }



Original: <output list> -> <variable_list> | STR_L | ε 	(changed the grammar here)

First set: (<output list>) -> { AVID_T, SVID_T, STR_L, ε }


Original: <arithmetic expression> - >
<unary arithmetic expression>  
| <additive arithmetic expression>	

First set: 
(<arithmetic expression>) = { ART_OP_T(PLUS), ART_OP_T(MINUS), AVID_T, FPL_T, INL_T, LPR_T }



Original:<unary arithmetic expression> ->
   	-  <primary arithmetic expression> 
| + <primary arithmetic expression>

First set: (<output statement>) = { ART_OP_T(PLUS), ART_OP_T(MINUS) }



















Original: <additive arithmetic expression> ->
  	<additive arithmetic expression> +  <multiplicative arithmetic expression>
 
| <additive arithmetic expression>  -  <multiplicative arithmetic expression>
| <multiplicative arithmetic expression>

Eliminate left recusion:
 <additive arithmetic expression> -> 
<multiplicative arithmetic expression> <additive arithmetic expression’>
	<additive arithmetic expression’> ->
		+ <multiplicative arithmetic expression> <additive arithmetic expression’>
		| - <multiplicative arithmetic expression> <additive arithmetic expression’>
		| ε

First set:	<additive arithmetic expression> = { AVID_T, FPL_T, INL_T, LPR_T }
<additive arithmetic expression’> = { ART_OP_T(PLUS), ART_OP_T(MINUS), ε }
Original: <multiplicative arithmetic expression> ->
 	<multiplicative arithmetic expression> * <primary arithmetic expression>
| <multiplicative arithmetic expression> / <primary arithmetic expression>
| <primary arithmetic expression>

Eliminate left recursion: 
<multiplicative arithmetic expression> ->
		<primary arithmetic expression> <multiplicative arithmetic expression’>
	<multiplicative arithmetic expression’> ->
		* <primary arithmetic expression> <multiplicative arithmetic expression’>
		| / <primary arithmetic expression> <multiplicative arithmetic expression’>
		| ε

First set:	(<multiplicative arithmetic expression>) = {AVID_T, FPL_T, INL_T, LPR_T }
(<multiplicative arithmetic expression’>) = { ART_OP_T(MULT), ART_OP_T(DIV), ε }



Original: <primary arithmetic expression> ->
  	AVID_T
| FPL_T
| INL_T
| (<arithmetic expression>)	

First set: (<primary arithmetic expression>) = { AVID_T, FPL_T, INL_T, LPR_T }



Original: <string expression> ->
 	<primary string expression>
| <string expression>  #  <primary string expression>

Rearange: <string expression> -> 
		<string expression>  #  <primary string expression>
	| <primary string expression>

Eliminate left recusion: 	
<string expression> -> <primary string expression> <string expression’>
	<string expression’> -> #  <primary string expression> <string expression’> | ε

First set: 	(<string expression>) = { SVID_T, STR_T }
		(<string expression’>) = { SCC_OP_T, ε }



Original: <primary string expression> -> SVID_T | STR_T

First set: (<primary string expression>) = { SVID_T, STR_T }



Original: <conditional expression> -> <logical OR expression>

First set: (<conditional expression>) = { AVID_T, FPL_T, INL_T, SVID_T, STR_T }



Original: <logical  OR expression> ->
   	<logical AND expression>
   	| <logical OR expression>  .OR.  <logical AND expression>

Rearange: 
<logical  OR expression> ->
		<logical OR expression>  .OR.  <logical AND expression>
		| <logical AND expression>

Eliminate left recursion: 	
<logical  OR expression> -> <logical AND expression> <logical  OR expression’>
	<logical  OR expression’> -> 
		.OR.  <logical AND expression> <logical  OR expression’> | ε

First set: 	(<logical  OR expression>) = { AVID_T, FPL_T, INL_T, SVID_T, STR_T }
		(<logical  OR expression’>) = { REL_OP_T(OR), ε }
Original: <logical AND expression> ->
   	<relational expression>
   	| <logical AND expression> .AND.  <relational expression>	 

Rearange: 
<logical AND expression> -> 
		<logical AND expression> .AND.  <relational expression>
		| <relational expression>

Eliminate left recursion: 	
<logical AND expression> -> <relational expression> <logical AND expression’>
	<logical AND expression’> ->
		.AND.  <relational expression> <logical AND expression’> | ε

First set: 	(<logical AND expression>) = { AVID_T, FPL_T, INL_T, SVID_T, STR_T }
		(<logical AND expression’>) = { REL_OP_T(AND),  ε }



Original: <relational expression> ->
| <primary a_relational  expression>  <rela op>   <primary a_relational  expression>
 
| <primary s_relational  expression>  <rela op>  <primary s_relational  expression> 

First set: (<relational expression>) = { AVID_T, FPL_T, INL_T, SVID_T, STR_T }



Original: <rela op> -> == | <> | > | < 

First set: (<rela op>) = { ==, <>, >, <  }



Original: <primary a_relational expression> ->
  	AVID_T
| FPL_T
| INL_T

First set: (<primary a_relational expression>) = { AVID_T, FPL_T, INL_T }






Original: <primary s_relational expression> -> <primary string expression>

First set: (<primary s_relational expression>) = { SVID_T, STR_T }
