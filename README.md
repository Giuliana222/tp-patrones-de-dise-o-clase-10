Singleton: 
Class singleton:
  _instancia = none

  def__new__(cls):
   if not cls._instancia:
      cls._instancia = super().__new__(cls)
   return cls._instancia

   a = singleton()
   b = singleton()
   print(a is b) # true (misma instancia)

   factory:
    Class perro:
      def hablar(self):return "Guau¡"

    Class gato:
      def hablar(self):return "Miau¡"

      Class fabricaAnimal:
        @staticmethod
        def crear(tipo):
          return {"perro":perro,"gato":gato}.get(tipo,lamdba:none)()

     animal = fabricaAnimal.crear("perro")
     print(animal.hablar()) 

     Repository:
     Class RepositorioUsuario:
     def__init__(self):
      self._datos = {}

      def guardar(self,id,nombre):
       self._datos[id] = nombre

       def obtener(self,id):
        return self._datos.get(id)

        repo = RepositorioUsuario()
        repo.guardar(1,"ana")
        print(repo.obtener(1))
    
