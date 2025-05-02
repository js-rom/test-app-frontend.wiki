Vamos a plantear la arquitectura para determinar una forma uniforme de llamar a una API Rest,  proporcionando posibilidades de crecimiento y evolución a la aplicación.

Primero, analicemos lo que nos proporciona Angular para hacer peticiones Http.

## Biblioteca Http Angular

Por un lado tenemos el paquete de Angular '@angular/common/http' que nos ofrece los servicios http como httpClient y otras clases para hacer peticiones mas cokmplejas como parametros, headers, etc...

![common-http](https://github.com/user-attachments/assets/8389f34b-f1d2-4eb8-931b-9f31f87fd43d)


Esta es un biblioteca de Angular de más alto nivel que la bibliteca de Http nativa de Javascript pero aún así sigue siendo de demasiado bajo nivel para trabajar directamente con ella continuamente en nuestros componentes de Angular. Tiene demasiadas opcioneslas cuales nos llevarán un tiempo conocer cada una de llas y como usarlas e incluso habrá muchas clases que nunca necesitaremos usar.

Por ello, es recomendable hacer una fachada de esta biblioteca con las 7 u 8 peticiones que solemos hacer en nuestra aplicación, envolviendo de esta manera la compolejidad en la fachada y el resto de la aplicación no tendrá que conocer detalles de como implementar peticiones en la biblioteca de bajo nivel de Angular, si no que simplementa harán uso de la API de la fachada.

> Una fachada es un patrón de diseño que provee una interfaz común a un conjunto de interfaces de un subsistema. Una facha define una interfaz de alto nivel que facilita el uso del subsistema.

## Http Service

En la clase HttpService podemos encontrar la dachada Http, está implementada mediante un patrón Builder para hacer aún mas sencillo su uso.
HttpService se encuentra en el paquete core porque es una clase que la vamos a querer utilizar en todas nuestras aplicaciones Angular.

![http-service-architecture](https://github.com/user-attachments/assets/15c9fc5d-f51b-4875-8e0d-2bae1286a4ff)

[http-service-architecture.txt](https://github.com/user-attachments/files/20014529/http-service-architecture.txt)

En el diagrama podemos ver como el compoente no usa directamente del servicio genérico (fachada) HttpService porque este servicio es muy genérico para un componente concreto. El componente usará un servicio concreto MyComponentService que contiene solo las operaciones que el componente necesita. MyComponentService a su vez utiliza el servicio genérico HttpService el cual se basa en la biblioteca nativa de Angular. 

**El componente Nunca usará el servicio genérico HttpService**

En el componente tampoco manejaremos datos sueltos sino que usaremos una interfaz para definir la estructura de los datos con los que vamos a trabajar.

En vez de tener muchas interfaces para repesentar diferentes estructuras de datos es preferible usar en los atributo el símbolo "?" de typescript para indicar de que ese atributo puede venir o no en la respuesta porque puede que solicitemos un item que no tenga descripción, **es preferible que el atributo no venga en la respuesta a que venga el atributo con un null**.

El componente conoce a Item, al servicio concreto MyComponentServie y a los Observable de rxjs porque el componente se tiene que suscribir a unos datos asíncronos que no sabe cuando llegarán.

Código de la facha HttpService:
```typescript
import { Injectable } from '@angular/core';
import { Router } from '@angular/router';
import { HttpClient, HttpHeaders, HttpParams, HttpResponse } from '@angular/common/http';
import { MatSnackBar } from '@angular/material/snack-bar';
import { EMPTY, Observable, throwError } from 'rxjs';
import { catchError, map } from 'rxjs/operators';

// import {AppError} from '@core/models/app-error.model';

export interface HttpOptions {
    headers: HttpHeaders;
    params: HttpParams;
    responseType: 'json' | 'blob';
    observe: 'response';
}

@Injectable({ providedIn: 'root' })
export class HttpService {
    static readonly CONNECTION_REFUSE = 0;
    static readonly UNAUTHORIZED = 401;

    private headers!: HttpHeaders;
    private params!: HttpParams;
    private responseType!: 'json' | 'blob';
    private successfulNotification: string | undefined;
    private errorNotification: string | undefined;

    constructor(private readonly http: HttpClient, private readonly snackBar: MatSnackBar, private readonly router: Router) {
        this.resetOptions();
    }

    private resetOptions(): void {
        this.headers = new HttpHeaders();
        this.params = new HttpParams();
        this.responseType = 'json';
    }

    param(key: string, value: string): this {
        if (value != null) {
            this.params = this.params.append(key, value); // This class is immutable
        }
        return this;
    }

    paramsFrom(dto: any): this {
        Object.getOwnPropertyNames(dto)
            .forEach(item => this.param(item, dto[item]));
        return this;
    }

    successful(notification = 'Successful'): this {
        this.successfulNotification = notification;
        return this;
    }

    error(notification: string): this {
        this.errorNotification = notification;
        return this;
    }

    pdf(): this {
        this.responseType = 'blob';
        this.header('Accept', 'application/pdf , application/json');
        return this;
    }

    header(key: string, value: string): this {
        if (value != null) {
            this.headers = this.headers.append(key, value); // This class is immutable
        }
        return this;
    }

    get(endpoint: string): Observable<any> {
        return this.http
            .get(endpoint, this.createOptions())
            .pipe(
                map(response => this.extractData(response)),
                catchError(error => this.handleError(error))
            );
    }

    private createOptions(): any {
        const options: any = {
            headers: this.headers,
            params: this.params,
            responseType: this.responseType,
            observe: 'response'
        };
        this.resetOptions();
        return options;
    }

    private extractData(response: any): any {
        if (this.successfulNotification) {
            this.snackBar.open(this.successfulNotification, '', {
                duration: 2000
            });
            this.successfulNotification = undefined;
        }
        const contentType = response.headers.get('content-type');
        if (contentType) {
            if (contentType.indexOf('application/pdf') !== -1) {
                const blob = new Blob([response.body], { type: 'application/pdf' });
                window.open(window.URL.createObjectURL(blob));
                return null;
            } else if (contentType.indexOf('application/json') !== -1) {
                return response.body; // with 'text': JSON.parse(response.body);
            }
        } else {
            return response;
        }
    }

    private handleError(response: any): Observable<never> {
        if (response.status === HttpService.UNAUTHORIZED) {
            this.showError('Unauthorized');
            this.router.navigate(['']).then();
            return EMPTY;
        } else if (response.status === HttpService.CONNECTION_REFUSE) {
            this.showError('Connection Refuse');
            return EMPTY;
        } else {
            try {
                const error = response.error; // with 'text': JSON.parse(response.error);
                this.showError(error.error + ' (' + response.status + '): ' + error.message);
                return throwError(() => error);
            } catch (e) {
                this.showError('Not response');
                return throwError(() => response.error);
            }
        }
    }

    private showError(notification: string): void {
        const message = this.errorNotification ?? notification;
        this.snackBar.open(message, 'Error', { duration: 5000 });
        this.errorNotification = undefined;
    }

    post(endpoint: string, body?: object): Observable<any> {
        return this.http
            .post(endpoint, body, this.createOptions())
            .pipe(
                map(response => this.extractData(response)),
                catchError(error => this.handleError(error))
            );
    }

    put(endpoint: string, body?: object): Observable<any> {
        return this.http
            .put(endpoint, body, this.createOptions())
            .pipe(
                map(response => this.extractData(response)),
                catchError(error => this.handleError(error))
            );
    }

    patch(endpoint: string, body?: object): Observable<any> {
        return this.http
            .patch(endpoint, body, this.createOptions())
            .pipe(
                map(response => this.extractData(response)),
                catchError(error => this.handleError(error))
            );
    }

    delete(endpoint: string): Observable<any> {
        return this.http
            .delete(endpoint, this.createOptions())
            .pipe(
                map(response => this.extractData(response)),
                catchError(error => this.handleError(error)));
    }

    authBasic(mobile: number, password: string): this {
        return this.header('Authorization', 'Basic ' + btoa('${mobile}:${password}'));
    }

}

```

