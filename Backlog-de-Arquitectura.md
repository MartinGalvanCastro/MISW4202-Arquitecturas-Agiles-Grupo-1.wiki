## HU001 Autenticación multifactor
Como administrador del sistema, cuando un gestor intenta iniciar sesión, dado que el sistema está en operación normal, quiero que se requiera autenticación multifactor (MFA) para asegurar que solo personal autorizado acceda a información confidencial. Esto debe suceder en el 100% de los inicios de sesión.

## HU002 Acceso restringido a información confidencial
Como cliente de ABCall, cuando se transmita mi información financiera, dado que el sistema está en operación normal, quiero que los datos estén cifrados durante la transmisión para evitar accesos no autorizados. Esto debe suceder con cifrado TLS 1.3 en el 100% de los casos.

## HU003 Protección contra suplantación
Como administrador de seguridad, cuando cualquier gestor accede a información confidencial de un cliente, dado que el sistema está en operación normal, quiero que se registre un log detallado de cada acceso para poder auditar cualquier incidente de seguridad. Esto debe suceder en el 100% de los accesos.

## HU004 Integridad en transmisión de datos
Como administrador del sistema, cuando los datos financieros de los clientes se almacenan en la base de datos, dado que el sistema está en operación normal, quiero que los datos estén cifrados en reposo para evitar que se expongan en caso de violación de seguridad. Esto debe suceder en el 100% de los datos sensibles.

## HU005 Monitoreo de la disponibilidad del servicio
Como administrador de ABCall, cuando el sistema detecte una posible sobrecarga que pueda impactar la disponibilidad del servicio,
dado que el sistema está en operación de estrés, quiero que se genere una alerta inmediata y se ejecuten procedimientos automáticos de balanceo de carga, para prevenir que los usuarios legítimos experimenten interrupciones o tiempos de respuesta prolongados, esto debe suceder el 100% de las veces.

# HU006 Acceso restringido a información confidencial
Como gestor de ABCall, cuando accedo a la información confidencial de un cliente, dado que el sistema está en operación normal, quiero que solo los gestores con permisos adecuados puedan visualizar la información confidencial para proteger la privacidad de los clientes. Esto debe suceder con validación de roles en cada acceso.

