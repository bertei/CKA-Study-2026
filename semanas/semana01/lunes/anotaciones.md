- Pod es el objeto mas chico y que representa a los servicios en el mundo k8s.
- A grandes rasgos, lo mas comun es la relacion 1 pod = 1 servicio (app, whatever). Pero un pod puede tener varios contenedores (init container que ejecuta alguna configuracion antes de crear el pod (container principal) o side-container que son contenedores que corren a la par)
- Un pod vive dentro de un contexto/namespace. Un namespace/contexto es una forma de aislar componentes en un lugar.
Mayormente se aisla: deployment (pod + replicaset) + service. Pero pueden incluir: pvc/pv (volumenes), ingress.
- El manifiseto del pod (como los demas objetos) tienem varias keys claves (api, kind, metadata, spec)
- El componente que se encarga de velar por la disponibilidad de los pods es conocido como ReplicaController (ahora llamado ReplicaSet). ReplicaSet es un objeto como Pod que vive independientemente, aunque replicaset se encarga de trabajar sobre pods. Es el manifiesto donde definimos la cantidad de replicas que queremos que esten corriendo en el namespace/cluster.
A traves del parametro 'replicas: x' es como definimos esto. Los ReplicaSet se conectan con los pods o mejor dicho, los pods a los replicasets con un parametro en 'spec: selector: mattchLabels: key: value'.
- Un deployment es el manifiesto que mas se suele crear/modificar. Es un wrapper donde se configura el pod + replicaset + service y mas configuraciones.
