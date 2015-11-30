/*la consulta se realiza mediante hsql similar al sql solo que en vez de utilizar las tablas son los nombre de los     objetos lo que se filtran*/



     Query qry_persona= session.createQuery("from Persona");
   
       List<Persona> list_personas=qry_persona.list();
       
       for(Persona objpersonaActual : list_personas){
       
           System.out.println("ID: "+objpersonaActual.getId()+" "+objpersonaActual.getNombre()+" "+objpersonaActual.getApellido_pat()+" "+objpersonaActual.getApellido_mat());
       }