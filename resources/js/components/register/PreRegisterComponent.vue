<template>
    <div>
        <!-- <ad-packs-component></ad-packs-component> -->
        <h4 class="text-center"><b>Pre-registro</b></h4>
        <b-alert class="mb-3 mt-2" variant="warning" show>
            <b>NO HAY CAMBIOS NI DEVOLUCIONES</b>
        </b-alert>
        <!-- TUTORIAL -->
        <b-alert v-if="consAccepted && checkCIE" class="mb-3 mt-2" variant="dark" show>
            <h6>
                <b>
                    Si necesitas ayuda para realizar tu pre-registro, puedes descargar este 
                    <a :href="sistema == 'MAJESTIC EDUCATION' ? 'https://www.dropbox.com/scl/fi/vipojpvxgbrbaed5jk0sw/TUTORIAL-PRE-REGISTRO-MAJESTICEDUCATION.pdf?rlkey=smkwzss2rrtp36r91wu91g0ho&dl=1':'https://www.dropbox.com/scl/fi/xikn90xnyjv8hoi5zzpcn/TUTORIAL-PRE-REGISTRO-OMEGABOOK.pdf?rlkey=edic0dlugbqj6aemxmimo188n&dl=1'">tutorial</a> que te guiará paso a paso.
                </b>
            </h6>
            <h6><b>Requisitos</b></h6>
            <hr>
            <label>Al comprar tu libro con nosotros te ofrecemos la garantía y seguridad de que te será entregado. Te invitamos a <b>NO</b> realizar la compra de tu libro en línea (Amazon, Mercado Libre, entre otras).</label>
        </b-alert>
        <p v-else><b>SI NO CUENTAS CON TU REFERENCIA CIE, COMUNÍCATE A ATENCIÓN A CLIENTES.</b></p>
        <div v-if="consAccepted">
            <!-- NUMERO DE CUENTA AL CUAL SE DEPOSITO -->
            <b-row>
                <b-col sm="9">
                    <b-form-group label="Número de (convenio, cuenta o CLABE) al que se realizó el depósito.">
                        <b-form-input v-model="cuenta" :disabled="load || statusCuenta"
                            type="number" required
                        ></b-form-input>
                    </b-form-group>
                </b-col>
                <b-col sm="3">
                    <b-button class="mt-4" @click="checkCuenta()" pill
                        id="btnPre" :disabled="load || statusCuenta">
                        <b-icon-arrow-right-circle-fill></b-icon-arrow-right-circle-fill> Continuar
                    </b-button>
                </b-col>
            </b-row>
            <!-- FORM -->
            <form @submit="onSubmit" enctype="multipart/form-data" method="POST">
                <!-- Datos del alumno -->
                <div>
                    <h5><b>Datos del alumno</b></h5>
                    <b-row>
                        <b-col>
                            <b-form-group label="Nombre (Completo)">
                                <b-form-input v-model="form.name" :disabled="load || !statusCuenta"
                                    style="text-transform:uppercase;" required
                                ></b-form-input>
                                <div v-if="errors && errors.name" class="text-danger">
                                    El campo 'Nombre' es obligatorio y debe tener al menos 3 caracteres.
                                </div>
                            </b-form-group>
                        </b-col>
                        <b-col>
                            <b-form-group label="Correo electrónico:">
                                <b-form-input v-model="form.email" onpaste="return false;" oncopy="return false;"
                                    type="email" required :disabled="load || !statusCuenta"
                                ></b-form-input>
                                <div v-if="errors && errors.email" class="text-danger">
                                    <b>El campo 'Correo electrónico' es obligatorio.</b>
                                </div>
                            </b-form-group>
                        </b-col>
                    </b-row>
                    <b-row>
                        <b-col>
                            <b-form-group label="Apellidos (Completo)">
                                <b-form-input v-model="form.lastname" :disabled="load || !statusCuenta"
                                    style="text-transform:uppercase;" required
                                ></b-form-input>
                                <div v-if="errors && errors.lastname" class="text-danger">
                                    El campo 'Apellidos' es obligatorio y debe tener al menos 5 caracteres.
                                </div>
                            </b-form-group>
                        </b-col>
                        <b-col>
                            <b-form-group label="Correo electrónico (CONFIRMAR):">
                                <b-form-input v-model="form.email_confirmation" onpaste="return false;" oncopy="return false;"
                                    type="email" required :disabled="load || !statusCuenta"
                                ></b-form-input>
                                <div v-if="errors && errors.email_confirmation" class="text-danger">
                                    <b>Los campos 'Correo electrónico' deben ser idénticos.</b>
                                </div>
                            </b-form-group>
                        </b-col>
                    </b-row>
                    <b-row>
                        <b-col>
                            <b-form-group label="Numero de teléfono">
                                <b-form-input v-model="form.telephone" :disabled="load || !statusCuenta" required
                                    minlength="10" maxlength="10"
                                ></b-form-input>
                                <div v-if="errors && errors.telephone" class="text-danger">
                                    El campo 'Número de teléfono' es obligatorio y debe tener 10 dígitos.
                                </div>
                            </b-form-group>
                        </b-col>
                        <b-col></b-col>
                    </b-row>
                    <b-row>
                        <b-col sm="5" v-if="this.bank.tipo == 'CIE'">
                            <b-form-group label="Referencia">
                                <b-form-input v-model="form.referencia" :disabled="load || !statusCuenta || !selBook" required
                                    style="text-transform:uppercase;"
                                ></b-form-input>
                            </b-form-group>
                        </b-col>
                        <b-col sm="1" v-if="this.bank.tipo == 'CIE'">
                            <b-button pill size="sm" id="btnPre" class="mt-4" :disabled="load || !statusCuenta || !selBook"
                                @click="searchReferencia()">
                                <b-icon-search></b-icon-search>
                            </b-button>
                        </b-col>
                        <b-col>
                            <b-form-group label="Plantel:">
                                <b-form-select v-model="form.school"
                                    :options="schools" @change="selectPlantel()"
                                    required :disabled="load || !statusCuenta || !selBook || !checkReferencia"
                                ></b-form-select>
                            </b-form-group>
                        </b-col>
                    </b-row>
                    <b-alert v-if="form.email.length > 0" show variant="info">
                        <b-icon-info-circle></b-icon-info-circle> <b>Importante</b> <br>
                        <p>
                            Ingresa un correo electrónico que utilices con frecuencia, ya que en él te enviaremos la notificación sobre la aceptación de tu pre-registro. Por favor, asegúrate de que esté escrito correctamente
                        </p>
                    </b-alert>
                </div>
                <!-- Datos del libro -->
                <div>
                    <b-alert v-if="sistema == 'OMEGA BOOK' && 
                        (form.school == 19 || form.school == 27 || form.school == 34 || form.school == 45 || form.school == 76 || form.school == 96)" 
                        show variant="warning">
                        <b-icon-info-circle></b-icon-info-circle> <b>IMPORTANTE </b> <br>
                        <p>
                            A PARTIR DEL 11 DE JULIO DEL 2024 EL LIBRO DIGITAL DE LA SERIE WORLD ENGLISH SE SURTIRÁ CON LA PLATAFORMA SPARK. SI TIENES ALGUNA DUDA FAVOR DE COMUNICARSE CON SU DOCENTE.
                        </p>
                    </b-alert>
                    <h5><b>Datos del libro</b></h5>
                    <b-row>
                        <b-col>
                            <b-form-group label="Libro:">
                                <b-form-select v-model="valueBook" @change="selectBook()"
                                    :options="books" required :disabled="load || selSchool"
                                ></b-form-select>
                            </b-form-group>
                        </b-col>
                        <b-col sm="2">
                            <b-form-group label="Numero de piezas">
                                <b-form-input v-model="form.quantity" @change="setQuantity()"
                                    required type="number" :disabled="load || selBook"
                                ></b-form-input>
                            </b-form-group>
                        </b-col>
                        <b-col sm="2">
                            <b-form-group label="Precio del libro">
                                ${{ form.price | numeral('0,0') }}
                            </b-form-group>
                        </b-col>
                        <b-col sm="2">
                            <b-form-group label="Total">
                                ${{ form.a_depositar | numeral('0,0') }}
                            </b-form-group>
                        </b-col>
                    </b-row>
                    <b-alert v-if="valueBook !== null" show variant="info">
                        <b-icon-info-circle></b-icon-info-circle> <b>Importante</b> 
                        <label>
                            Asegúrate de que el libro seleccionado sea el correcto, ya que una vez guardado tu pre-registro, no podrás modificarlo ni cambiar el libro.
                        </label><br>
                        <label v-if="valueBook.name.includes('DIGITAL')">
                            Verifica que tu correo electrónico esté escrito correctamente, ya que, si tu pre-registro es aceptado, te enviaremos el código para acceder a tu libro
                        </label>
                        <label v-if="form.school == 13">
                            Si requieres el libro físico, comunícate al <b>56 2741 1481</b> o al <b>56 2741 0930</b>.
                        </label>
                    </b-alert>
                    <hr>
                </div>
                <!-- Datos del libro solo para HORIZONTES DE CECYT -->
                <div v-if="form.school == 29 && valueBook !== null && valueBook.name.includes('HORIZONTES')">
                    <b-row>
                        <b-col>
                            <b-form-group label="Nombre del profesor">
                                <b-form-input v-model="form.teacher" :disabled="load || selSchool"
                                    style="text-transform:uppercase;" required
                                ></b-form-input>
                            </b-form-group>
                        </b-col>
                        <b-col>
                            <b-form-group label="Grupo">
                                <b-form-input v-model="form.group" :disabled="load || selSchool"
                                    style="text-transform:uppercase;" required
                                ></b-form-input>
                            </b-form-group>
                        </b-col>
                    </b-row>
                    <hr>
                </div>
                <!-- Datos del pago -->
                <div v-if="statusCuenta">
                    <b-row>
                        <b-col><h5><b>Datos del pago</b></h5></b-col>
                        <b-col class="text-right">
                            <b-button variant="light" :disabled="load || selBook" @click="addComprobante()" pill>
                                <b-icon-plus-circle-fill></b-icon-plus-circle-fill> Agregar otro pago
                            </b-button>
                        </b-col>
                    </b-row>
                    <b-alert v-if="!selBook" variant="primary" show>
                        Los datos que ingresarás a continuación deben ser obtenidos de tu comprobante de pago.
                    </b-alert>
                    <div v-for="(comprobante, i) in form.comprobantes" v-bind:key="i">
                        <div class="text-right" v-if="i > 0">
                            <b-button variant="secondary" pill @click="deleteComprobante(i)">
                                <b-icon-dash-circle-fill></b-icon-dash-circle-fill> Eliminar
                            </b-button>
                        </div>
                        <b-row>
                            <!-- TIPO DE PAGO - BANCO -->
                            <b-col>
                                <!-- BANCOMER -->
                                <div v-if="bank.bank == 'BANCOMER'">
                                    <b-form-group label="Tipo de pago:">
                                        <b-form-select v-if="bank.tipo == 'CIE'"
                                            v-model="comprobante.type" :disabled="load || selBook"
                                            :options="typesBancomer" required>
                                        </b-form-select>
                                        <b-form-select v-else v-model="comprobante.type" :disabled="load || selBook"
                                            :options="tipo == 'externo' ? types:typesCompleto" required>
                                        </b-form-select>
                                    </b-form-group>
                                </div>
                                <!-- BANCO AZTECA -->
                                <b-form-group v-if="bank.bank == 'BANCO AZTECA'"
                                    label="Tipo de pago (BANCO AZTECA):">
                                    <b-form-select v-model="comprobante.type" :disabled="load || selBook"
                                        :options="typesBAzteca" required>
                                    </b-form-select>
                                </b-form-group>
                            </b-col>
                            <!-- TRANFERENCIA - SELECCIONAR BANCO -->
                            <b-col v-if="comprobante.type == 'transferencia' && bank.tipo !== 'CIE'">
                                <b-form-group label="Banco:" v-b-tooltip.hover title="Donde se realizó el pago">
                                    <b-form-select v-model="comprobante.bank" :disabled="load || selBook"
                                        :options="banks" required
                                    ></b-form-select>
                                </b-form-group>
                                <b-input v-if="comprobante.bank === 'OTRO'" v-model="specifyBank" 
                                    v-b-tooltip.hover title="Por favor, escribe el nombre del banco"
                                    placeholder="Nombre del banco" required style="text-transform:uppercase;"
                                    @keyup="posicion = i">
                                </b-input>
                            </b-col>
                            <b-col v-if="comprobante.type == 'transferencia' && bank.tipo === 'CIE'">
                                <b-form-group label="Banco:">
                                    <b-form-select v-model="comprobante.bank" :disabled="load || selBook"
                                        :options="bankBBVA" required
                                    ></b-form-select>
                                </b-form-group>
                            </b-col>
                            <!-- FECHA DEL PAGO -->
                            <b-col>
                                <b-form-group label="Fecha de pago"
                                    title="En tu comprobante puede aparecer como Fecha de pago, Fecha y Hora, Fecha de aplicación o Fecha de operación">
                                    <b-form-datepicker required :disabled="load || selBook" v-model="comprobante.date"></b-form-datepicker>
                                </b-form-group>
                            </b-col>
                            <!-- IMPORTE DEPOSITADO -->
                            <b-col>
                                <b-form-group label="Importe"
                                    v-b-tooltip.hover title="En tu comprobante puede aparecer como Importe, Monto o Cantidad">
                                    <b-form-input v-model="comprobante.total" :disabled="load || selBook"
                                        required type="number" step="0.01" min="1" 
                                    ></b-form-input>
                                </b-form-group>
                            </b-col>
                        </b-row>
                        <!-- OTROS DATOS -->
                        <b-row>
                            <!-- NUMERO DE CAJERO / SUCURSAL -->
                            <b-col>
                                <b-form-group v-if="comprobante.type == 'practicaja' || comprobante.type == 'ventanilla'" 
                                    id="tooltip-target-numero"
                                    :label="`Número de ${comprobante.type == 'practicaja' ? 'cajero' : 'sucursal'}`" >
                                    <b-form-input v-model="comprobante.cajero" minlength="4" maxlength="8"
                                        :disabled="load || selBook" required
                                    ></b-form-input>
                                    <b-tooltip target="tooltip-target-numero" triggers="hover">
                                        <p v-if="comprobante.type == 'ventanilla'">En tu comprobante aparece como <b>SUCURSAL</b> debajo de <b>FECHA / HORA</b>.</p>
                                        <p v-if="comprobante.type == 'practicaja'">En tu comprobante aparece como <b>CAJERO</b> en la parte superior, al final de <b>FECHA HORA</b>.</p>
                                    </b-tooltip>
                                </b-form-group>
                            </b-col>
                            <!-- LUGAR DE PAGO -->
                            <b-col>
                                <b-form-group v-if="comprobante.type !== 'BANCO AZTECA' && comprobante.type !== 'transferencia' && comprobante.type !== null"
                                    label="Plaza o sucursal donde se realizo el pago:">
                                    <b-form-input v-model="comprobante.plaza" :disabled="load || selBook"
                                        style="text-transform:uppercase;" required
                                    ></b-form-input>
                                </b-form-group>
                            </b-col>
                        </b-row>
                        <b-row>
                            <!-- FOLIO, REFERENCIA -->
                            <b-col>
                                <!-- DEPOSITO PRACTICAJA / VENTANILLA / BANCO AZTECA -->
                                <div v-if="comprobante.type !== 'transferencia'">
                                    <!-- PRACTICAJA -->
                                    <b-form-group v-if="comprobante.type == 'practicaja'" label="Folio" 
                                        v-b-tooltip.hover title="Ingresar los cuatro números que aparecen en FOLIO de tu comprobante de pago">
                                        <b-form-input v-model="comprobante.folio" minlength="4" maxlength="4"
                                            :disabled="load || selBook" required
                                        ></b-form-input>
                                    </b-form-group>
                                    <!-- VENTANILLA -->
                                    <b-form-group v-if="comprobante.type == 'ventanilla'" label="Movimiento" 
                                        v-b-tooltip.hover title="Ingresar lo que aparece en MOVIMIENTO de tu comprobante de pago">
                                        <b-form-input v-model="comprobante.folio" minlength="5"
                                            :disabled="load || selBook" required
                                        ></b-form-input>
                                    </b-form-group>
                                    <!-- BANCO AZTECA -->
                                    <b-form-group v-if="comprobante.type == 'BANCO AZTECA'" label="Número de autorización" 
                                        v-b-tooltip.hover title="Ingresar lo que aparece en Número de autorización de tu comprobante de pago">
                                        <b-form-input v-model="comprobante.folio" minlength="5"
                                            :disabled="load || selBook" required
                                        ></b-form-input>
                                    </b-form-group>
                                </div>
                                <!-- TRANFERENCIA -->
                                <div v-if="comprobante.type === 'transferencia' && comprobante.bank !== null">
                                    <b-form-group v-if="comprobante.bank === 'BANCOMER'" label="Folio">
                                        <b-form-input v-model="comprobante.folio" type="text" minlength="7" maxlength="10"
                                            :disabled="load || selBook" required
                                        ></b-form-input>
                                    </b-form-group>
                                    <b-form-group v-if="comprobante.bank !== 'BANCOMER'" 
                                        label="Referencia" v-b-tooltip.hover title="En tu comprobante puede aparecer como Referencia, Referencia numérica o Numero de referencia">
                                        <b-form-input v-model="comprobante.folio" minlength="4"
                                            :disabled="load || selBook" required
                                        ></b-form-input>
                                    </b-form-group>
                                </div>
                            </b-col>
                            <!-- CONCEPTO, AUTORIZACIÓN -->
                            <b-col>
                                <!-- PRACTICAJA -->
                                <b-form-group v-if="comprobante.type == 'practicaja'" label="Autorización">
                                    <b-form-input v-model="comprobante.auto" :disabled="load || selBook"
                                        style="text-transform:uppercase;" required
                                    ></b-form-input>
                                </b-form-group>
                                <!-- VENTANILLA -->
                                <b-form-group v-if="comprobante.type == 'ventanilla'" label="Referencia">
                                    <b-form-input v-model="comprobante.auto" :disabled="load || selBook"
                                        style="text-transform:uppercase;" required  minlength="4"
                                    ></b-form-input>
                                </b-form-group>
                                <!-- TRANSFERENCIA -->
                                <div v-if="comprobante.type === 'transferencia' && comprobante.bank !== null">
                                    <!-- BANCOMER -->
                                    <b-form-group v-if="comprobante.bank === 'BANCOMER'" label="Motivo de pago">
                                        <b-form-input v-model="comprobante.auto" type="text" minlength="3"
                                            :disabled="load || selBook" required
                                        ></b-form-input>
                                    </b-form-group>
                                    <!-- OTROS BANCOS -->
                                    <b-form-group v-if="comprobante.bank !== 'BANCOMER'" label="Concepto" 
                                        v-b-tooltip.hover title="En tu comprobante puede aparecer como Concepto, Concepto de pago o Concepto de tranferencia. Te solicitamos escribirlo tal y como aparece (ya sean letras mayúsculas, minúsculas y/o números)">
                                        <b-form-input v-model="comprobante.auto" type="text" minlength="3"
                                            :disabled="load || selBook" required
                                        ></b-form-input>
                                    </b-form-group>
                                </div>
                                <!-- BANCO AZTECA -->
                                <b-form-group v-if="comprobante.type == 'BANCO AZTECA'" label="No. Operación" 
                                    v-b-tooltip.hover title="Ingresar lo que aparece en No. Operación de tu comprobante de pago">
                                    <b-form-input v-model="comprobante.auto" minlength="5"
                                        :disabled="load || selBook" required
                                    ></b-form-input>
                                </b-form-group>
                            </b-col>
                        </b-row>
                        <!-- PAGOS A TRAVES DE CIE -->
                        <b-row v-if="bank.tipo == 'CIE'">
                            <!-- GUIA CIE -->
                            <b-col>
                                <b-form-group label="GuÍa CIE">
                                    <b-form-input :disabled="load || selBook" v-model="comprobante.guia"
                                        required style="text-transform:uppercase;" minlength="3"
                                    ></b-form-input>
                                </b-form-group>
                            </b-col>
                            <!-- REFERENCIA -->
                            <b-col>
                                <b-form-group label="Referencia">
                                    <b-form-input :disabled="load || selBook" v-model="comprobante.referencia"
                                        required style="text-transform:uppercase;" minlength="3"
                                    ></b-form-input>
                                </b-form-group>
                            </b-col>
                        </b-row>
                    </div>
                    <hr>
                </div>
                <!-- COMPROBANTE(S) -->
                <b-row>
                    <b-col sm="9">
                        <h5><b>ADJUNTA UN ARCHIVO CON TU(S) COMPROBANTE(S) DE PAGO</b></h5>
                        <ul>
                            <!-- <li>Si realizaste más de un pago, sube la foto o archivo donde aparezcan los comprobantes.</li> -->
                            <li>Solo formato: <b>JPG</b>, <b>PNG</b>, <b>JPEG</b> o <b>PDF</b></li>
                            <li>Tamaño máximo: <b>3 MB</b></li>
                        </ul>
                    </b-col>
                    <b-col>
                        <input
                            :disabled="load || selBook" type="file" id="archivoType" 
                            v-on:change="fileChange" required>
                            <!-- multiple="multiple"  -->
                        <label for="archivoType"><b-icon-upload></b-icon-upload> Seleccionar archivo</label>
                        <p v-if="form.file">
                            Comprobante: <b>{{ form.file.name }}</b>
                        </p>
                        <div v-if="errors && errors.file" class="text-danger">
                            El comprobante es obligatorio, con un tamaño máximo de 3 MB y debe estar en uno de los siguientes formatos: JPG, PNG, JPEG o PDF.
                        </div>
                    </b-col>
                </b-row>
                <hr>
                <!-- GUARDAR -->
                <div>
                    <b-alert class="mt-2" v-if="load" show variant="warning">
                        <b-spinner small type="grow"></b-spinner> Guardando...<br>
                        Estamos guardando tus datos. Por favor, no cierres esta página hasta que hayamos terminado.
                    </b-alert>
                    <b-row class="mt-3">
                        <b-col>
                            <b-alert show variant="info">
                                <b-icon-info-circle></b-icon-info-circle> <b>Importante</b> <br>
                                <p>
                                    Antes de guardar tu pre-registro, verifica que todos tus datos sean correctos, ya que, en caso contrario, será rechazado.
                                </p>
                            </b-alert>
                        </b-col>
                        <b-col class="text-right mt-5" sm="3">
                            <b-button pill block :disabled="load || selBook" type="submit" id="btnPre">
                                <i class="fa fa-check-circle"></i> Guardar
                            </b-button>
                        </b-col>
                    </b-row>
                </div>
            </form>
            <!-- CONTACTO /INFORMACIÓN -->
            <b-alert variant="dark" show class="mt-5">
                <ul>
                    <li>Verifica que tu correo electrónico este escrito correctamente, ya que en el te notificaremos si tu registro fue aceptado o rechazado.</li>
                    <li>A veces los correos electrónicos pueden llegar como spam, es importante que revises en la sección de <b>SPAM</b> de tu correo electrónico en caso de que no lo visualices en <b>Recibidos</b>. </li>
                    <li>Aproximadamente de <b>48 a 72 hábiles</b> recibirás respuesta de tu registro.</li>
                    <li>Si tienes alguna duda o aclaración puedes comunicarte a los números que vienen abajo.</li>
                </ul>
            </b-alert>
        </div>
        <information-atencion></information-atencion>
        <!-- MODALS -->
         <!-- MENSAJE CONSIDERACIONES -->
         <b-modal v-model="modalConsider" size="lg" hide-footer>
            <template #modal-title><b>IMPORTANTE</b></template>
            <b-alert variant="warning" show>
                <p><b>AVISO DE MANTENIMIENTO PROGRAMADO</b></p>
                <p>Se comunica a todos los usuarios que, con el objetivo de optimizar nuestros servicios, la plataforma entrará en un periodo de mantenimiento del 19 de diciembre de 2026 al 3 de enero de 2027.</p>
                <p>El servicio se restablecerá de manera habitual el próximo 4 de enero. Agradecemos su valiosa comprensión.</p>
            </b-alert>
            <h6><b>ANTES DE REALIZAR TU REGISTRO TOMA EN CUENTA LO SIGUIENTE:</b></h6><hr>
            <div v-if="checkCIE == null" class="mb-3">
                <label><b>¿CUENTAS CON REFERENCIA CIE?</b></label>
                <b-form-radio-group id="radio-group-1" v-model="checkCIE" :options="options" name="radio-options"></b-form-radio-group>
            </div>
            <div v-if="checkCIE">
                <ul>
                    <li>EL REGISTRO SE DEBE REALIZAR DESDE UNA <b>COMPUTADORA</b></li>
                    <li>UTILIZA EL NAVEGADOR <b>FIREFOX</b></li>
                    <li>ANTES DE GUARDAR EL REGISTRO <b>VERIFICA LA INFORMACION INGRESADA</b> YA QUE NO CONTAMOS CON CAMBIOS NI DEVOLUCIONES</li>
                </ul>
                <p>EN CASO DE QUE NO SIGAS ESTAS INDICACIONES, <b>NO PODREMOS GARANTIZAR LA RECEPCION DE TU CORREO</b></p><hr>
                <b-row>
                    <b-col>
                        <b-form-checkbox v-model="checkAccept"
                            id="checkbox-1" name="checkbox-1"
                            value="accepted" unchecked-value="not_accepted"
                            >HE LEIDO LAS CONSIDERACIONES
                        </b-form-checkbox>
                    </b-col>
                    <b-col sm="2">
                        <b-button variant="info" pill :disabled="checkAccept == 'not_accepted'" @click="btnAccept()">Aceptar</b-button>
                    </b-col>
                </b-row>
            </div>
            <div v-if="checkCIE !== null && checkCIE == false" class="mb-5">
                <p><b>COMUNÍCATE A ATENCIÓN A CLIENTES</b></p>
                <information-atencion></information-atencion>
            </div>
         </b-modal>
    </div>
</template>

<script>
// OMEGA BOOK
// BANCOMER: 0172427206
// BANCOMER: 012180001724272063
// BANCO AZTECA: 09330153687444
// BANCO AZTECA: 5343810206998814
// MAJESTIC EDUCATION
// BANCOMER: 0189525114

// SWEETALERT
import swal from 'sweetalert';
import banksMixin from '../../mixins/banksMixin';
import booksMixin from '../../mixins/booksMixin';
import typesMixin from '../../mixins/typesMixin';
import AdPacksComponent from './ads/AdPacksComponent.vue';
import InformationAtencion from './InformationAtencion.vue';
export default {
    props: ['tipo', 'sistema'],
    mixins: [banksMixin,booksMixin,typesMixin],
    components: {AdPacksComponent, InformationAtencion},
    data(){
        return {
            load: false,
            specifyBank: null,
            form: {
                name: '', lastname: '', email: '', email_confirmation: '',
                telephone: null, school: null, book: null,
                quantity: 1, price: 0, a_depositar: 0,
                file: null,
                comprobantes: [{
                    type: null, folio: '', auto: '', clave: null, 
                    bank: null, total: null, date: null, plaza: '', cajero: '',
                    guia: null, referencia: null
                }],
                teacher: null, group: null,
                referencia: null
            },
            checkReferencia: false,
            schools: [],
            errors: {},
            selSchool: true,
            books: [],
            selBook: true,
            valueBook: null,
            a_depositar: null,
            cuenta: null,
            statusCuenta: false,
            posicion: null,
            bank: {
                bank: null,
                tipo: null,
                numero: null
            },
            modalConsider: false,
            checkAccept: 'not_accepted',
            consAccepted: false,
            checkCIE: null,
            options: [
                { text: 'SI', value: true },
                { text: 'NO', value: false }
            ]
        }
    },
    created: function () {
        this.modalConsider = true;
    },
    methods: {
        // BUSCAR REFERENCIA
        searchReferencia(){
            this.load = true;
            axios.get('/schools/search_ref', {params: {referencia: this.form.referencia, tipo_bank: this.bank.tipo}}).then(response => {
                if(response.data.length > 0){
                    this.schools.push({
                        value: null,
                        text: 'Selecciona una opción',
                        disabled: true
                    });
                    response.data.forEach(school => {
                        this.schools.push({
                            value: school.id,
                            text: `${school.name}`
                        });
                    });
                    this.checkReferencia = true;
                }
                this.load = false;
            }).catch(error => {
                this.load = false;
            });
        },
        // METODO PARA ACEPTAR LAS CONDICIONES
        btnAccept(){
            this.consAccepted = true;
            this.modalConsider = false;
            // // OBTENER TODAS LAS ESCUELAS ACIVAS
            // axios.get('/schools/index').then(response => {
            //     this.schools.push({
            //         value: null,
            //         text: 'Selecciona una opción',
            //         disabled: true
            //     });
            //     response.data.forEach(school => {
            //         this.schools.push({
            //             value: school.id,
            //             text: `${school.name}`
            //         });
            //     });
            // }).catch(error => { });
        },
        fileChange(e){
            var fileInput = document.getElementById('archivoType');
            var allowedExtensions = /(\.jpg|\.jpeg|\.png|\.pdf)$/i;
            
            if(allowedExtensions.exec(fileInput.value)){
                this.form.file = e.target.files[0];  
            } else {
                swal("Revisar formato de archivo", "Formato de archivo no permitido. Solo se aceptan los formatos JPG, JPEG, PNG o PDF.", "warning");
            }

            // this.acum_total();
            // if(this.a_depositar >= this.form.a_depositar){
            //     var fileInput = document.getElementById('archivoType');
            //     var allowedExtensions = /(\.jpg|\.jpeg|\.png)$/i;
            //     // |\.pdf
            //     if(allowedExtensions.exec(fileInput.value)){
            //         let files = e.target.files || e.dataTransfer.files;
            //         if (!files.length) return;
                    
            //         if((this.form.files.length + files.length) <= this.form.comprobantes.length){
            //             for (let i = files.length - 1; i >= 0; i--) {
            //                 this.form.files.push(files[i]);
            //             }
                        
            //             document.getElementById("archivoType").value = [];
            //         }
            //         else {
            //             swal("Revisar registro de pagos", `Solo tienes ${this.form.comprobantes.length} pago(s) registrado(s). El número de archivos debe corresponder al número de pagos que registres.`, "warning");
            //         }
            //     } else {
            //         swal("Revisar formato de archivo", "Revisar formato de archivo", "Formato de archivo no permitido, solo puede ser en formato imagen (jpg, jpeg, png)", "warning");
            //     }
            // } else {
            //     swal("Revisar total", "El total de los datos de pago que registraste tiene que ser igual o mayor al total de tu compra. Por favor revisa y corrige para poder continuar.", "warning");
            //     this.load = false;
            // }
        },
        onSubmit(e){
            e.preventDefault();
            this.load = true;
            this.acum_total();
            if(this.cuenta === this.bancomer1 || this.cuenta === this.bancomer2 || 
                 this.cuenta === this.nctame){
                if(this.a_depositar >= this.form.a_depositar && this.form.file){
                    this.save_all();
                } else {
                    swal("Revisar pago(s)", "Por favor, verifica que el total de los datos de pago que registraste sea igual o superior al total de tu compra.", "warning");
                    this.load = false;
                }
            } else {
                if(this.form.file){
                    this.save_all();
                } else {
                    swal("Comprobante", "Por favor sube tu comprobante de pago.", "warning");
                    this.load = false;
                }
            }
        },
        save_all(){
            let fd = this.attributes();
            axios.post('/student/preregister', fd).then(response => {
                if(response.data === 5)
                    swal("Referencia", "Por favor verifica que la referencia de los pagos que ingresaste, coincida con la de tu plantel.", "warning");
                if(response.data === 4)
                    swal("Revisar pago(s)", "Por favor, verifica que el total de los datos de pago que registraste sea igual o superior al total de tu compra.", "warning");
                if(response.data === 3) {
                    swal("Guardado", "Tus datos han sido guardados correctamente. En un plazo aproximado de 48 a 72 horas hábiles, recibirás un correo electrónico notificándote si tu pre-registro ha sido validado. Gracias.", "success")
                        .then((value) => {
                            location.href = '/student/register';
                        });
                }
                if(response.data === 1)
                    swal("Pre-registro en proceso", "Tienes un pre-registro en proceso de validación. Recibirás un correo electrónico notificándote si tu pre-registro ha sido validado. Gracias.", "info");
                if(response.data === 2)
                    swal("Pre-registro aceptado", "Tu pre-registro ha sido aceptado. Si no has recibido un correo electrónico de confirmación, por favor contáctanos al 56 2741 1481 o al 56 2741 0930", "info");
                this.errors = {};
                this.load = false;
            }).catch(error => {
                if(error.response.status === 422) {
                    this.errors = error.response.data.errors || {};
                    swal("Revisa tus datos", "Por favor, revisa que todos tus datos estén correctos e intenta guardar de nuevo.", "warning");
                } else {
                    swal("Ocurrio un problema.", "Por favor, intenta nuevamente guardar tu pre-registro.", "warning")
                        .then((value) => {
                            location.href = '/student/register';
                        });
                }
                this.load = false;
            });
        },
        attributes(){
            let formData = new FormData();
            if(this.specifyBank !== null) this.form.comprobantes[this.posicion].bank = this.specifyBank.toUpperCase();
            formData.append('name', this.form.name);
            formData.append('lastname', this.form.lastname);
            formData.append('email', this.form.email);
            formData.append('email_confirmation', this.form.email_confirmation); 
            formData.append('telephone', this.form.telephone);
            formData.append('school', this.form.school); 
            formData.append('book', this.form.book);
            formData.append('quantity', this.form.quantity);
            formData.append('price', this.form.price);
            formData.append('a_depositar', this.form.a_depositar);
            formData.append('depositado', this.a_depositar);
            formData.append('file', this.form.file);
            formData.append('teacher', this.form.teacher);
            formData.append('group', this.form.group);
            formData.append('referencia', this.form.referencia);
            formData.append('numcuenta', this.cuenta);
            formData.append('comprobantes', JSON.stringify(this.form.comprobantes));
            // for (var i = 0; i < this.form.files.length; i++) {
            //     let files = this.form.files[i];
            //     formData.append('files[]', files);
            // }
            
            return formData;
        },
        selectPlantel(){
            this.selSchool = true;
            axios.get('/schools/get_books', {params: {school_id: this.form.school}}).then(response => {
                this.form.book = null;
                this.school_select(response.data);
                this.selSchool = false;
            }).catch(error => {
                this.selSchool = false;
            });
        },
        selectBook(){
            this.form.book = this.valueBook.name;
            this.form.quantity = 1;
            this.form.price = this.valueBook.pivot.price;
            this.form.a_depositar = parseFloat(this.form.price) * parseInt(this.form.quantity);
            this.selBook = false;
        },
        addComprobante(){
            this.form.comprobantes.push({
                type: null, folio: '', auto: '', clave: null,
                bank: null, total: null, date: null, plaza: '', file: null, cajero: '',
                guia: null, referencia: null
            });
        },
        setQuantity(){
            if(parseInt(this.form.quantity) < 1) this.form.quantity = 1;

            this.form.a_depositar = parseFloat(this.form.price) * parseInt(this.form.quantity);
        },
        acum_total(){
            this.a_depositar = 0;
            this.form.comprobantes.forEach(comprobante => {
                this.a_depositar += parseFloat(comprobante.total);
            });
        },
        deleteComprobante(i){
            this.form.comprobantes.splice(i, 1);
        },
        checkCuenta() {
            this.load = true;
            axios.get('/folios/banks/show', { params: { numero: this.cuenta } }).then(response => {
                if ((this.sistema == 'MAJESTIC EDUCATION' && response.data.id) ||
                    (this.sistema == 'OMEGA BOOK' && response.data.id)) {
                    this.statusCuenta = true;
                    this.bank.bank = response.data.bank;
                    this.bank.tipo = response.data.tipo;
                    this.bank.numero = response.data.numero;
                    if(this.bank.tipo !== 'CIE'){
                        this.form.referencia = response.data.tipo;
                        this.searchReferencia();
                    }
                } else {
                    this.statusCuenta = false;
                    swal("Número de (convenio, cuenta o CLABE) incorrecto", "", "error");
                }
                this.load = false;
            }).catch(error => {
                this.load = false;
            });
        }
    }
}
</script>