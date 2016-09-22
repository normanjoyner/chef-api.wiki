Correct Syntax For Search Methods

**Simple Search : Exemple**

<pre>
chef.search("node", {q: "name:server1" }, function(err, res){
   if (err){console.log(error);}
   else{console.log(res);}
   });
</pre>
**Partial Search : Exemple** 
<pre>
chef.partialSearch("node", "chef_environment:prod", { name: ['name'] , 'ipaddress': ['ipaddress'] }, function(err, res){
  if (err){console.log(error);}
  else{console.log(res);}
});
</pre>