Για την υλοποίηση του JNDI καταρχάς θα πρέπει να δημιουργηθεί, εάν δεν υπάρχει ήδη, το αρχείο web.xml μέσα στο WebContent> WEB-INF> lib του project μας.

![web.xml location](https://github.com/aligmic/AcademicManager/blob/master/Docs/wikiimages/webxmlloc.png)

Οι γραμμές που σχετίζονται με το JNDI και που θα πρέπει να προστεθούν στο web.xml είναι highlighted στο ακόλουθο screenshot..
 ![web.xml settings](https://github.com/aligmic/AcademicManager/blob/master/Docs/wikiimages/webxmlset.png)

Στην συνέχεια επειδή χρησιμοποιούμε το Eclipse το οποίο δημιουργεί ένα αντίγραφο των ρυθμίσεων του Tomcat στο project “Servers” θα πρέπει να τροποποιήσουμε εκεί το context.xml.

 ![context.xml location](https://github.com/aligmic/AcademicManager/blob/master/Docs/wikiimages/contextloc.png)

 Οι γραμμές που πρέπει να προστεθούν μέσα στο context.xml φαίνονται στο ακόλουθο screenshot..

![context.xml settings](https://github.com/aligmic/AcademicManager/blob/master/Docs/wikiimages/contextset.png)
 
Σημειώστε ότι στο username και password θα βάλετε τα credentials που έχετε ορίσει για την πρόσβαση τοπικά στην βάση σας (academic_manager).