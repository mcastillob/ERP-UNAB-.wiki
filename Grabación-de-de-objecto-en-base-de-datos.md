` //inicio la fabrica de sesiones que se conectan a una base de datos embebida 
    Session session=  HibernateUtil.getSessionFactory().openSession();
    try{
        //se inicia una transaccion para asegurara la grabación 
       session.beginTransaction();
       
       //se crea un objeto persona con sus datos correspondientes 
        Persona objPersona=new Persona();
        objPersona.Rut=16122203;
        objPersona.Dv="8";
        objPersona.Nombre="Miguel";
        objPersona.Apellido_pat="Castillo";
        objPersona.Apellido_mat="Berrios";
       
       
        //se realiza la grabación del objeto persona en la base de datos 
        session.save(objPersona);
        
        //confirma la grabación 
        session.getTransaction().commit();`