¡Excelente idea! Registrar estos eventos de contacto es muy útil para entender qué productos generan más interés y optimizar tus estrategias.

Aquí tienes la solución completa:

**1. Modelo de Mongoose (`eventProductSchema.js`)**

Crea un archivo llamado `eventProductSchema.js` (por ejemplo, dentro de `src/utils/models/`):

```javascript
// src/utils/models/eventProductSchema.js
import mongoose from 'mongoose';

const eventProductSchema = new mongoose.Schema(
  {
    productId: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'Product', // Referencia al modelo Product
      required: true,
    },
    sellerId: {
      type: mongoose.Schema.Types.ObjectId,
      ref: 'Seller', // Asumiendo que tienes un modelo Seller, si no, ajústalo a User
      required: true,
    },
    userId: { // Opcional, si el usuario está logueado al hacer clic
      type: mongoose.Schema.Types.ObjectId,
      ref: 'User',
      required: false, // Puede que un usuario no logueado haga clic
    },
    source: {
      type: String,
      required: true,
      enum: ['whatsapp', 'phone_call', 'email_contact'], // Para futura expansión
      default: 'whatsapp',
    },
    eventTimestamp: { // Un timestamp específico para el evento, diferente de createdAt/updatedAt del documento
      type: Date,
      default: Date.now,
      required: true,
    },
    // Otros campos que podrían ser útiles:
    // userAgent: { type: String }, // Para saber desde qué dispositivo/navegador
    // ipAddress: { type: String }, // Con consideraciones de privacidad (GDPR)
    // pageUrl: { type: String } // Desde qué URL específica se hizo el clic
  },
  {
    timestamps: true, // Esto añade createdAt y updatedAt automáticamente para el registro del evento en la BD
  }
);

export const EventProduct =
  mongoose.models.EventProduct ||
  mongoose.model('EventProduct', eventProductSchema);

```

**Explicación de los campos:**

*   `productId`: ID del producto.
*   `sellerId`: ID del vendedor del producto.
*   `userId`: ID del usuario que hizo clic (si está logueado).
*   `source`: De dónde vino el contacto (por ahora, "whatsapp").
*   `eventTimestamp`: La fecha y hora exacta del clic.
*   `timestamps: true`: Añade `createdAt` y `updatedAt` al documento, útil para saber cuándo se creó el registro en la base de datos.

**2. Endpoint API (`src/app/api/events/product/route.js`)**

Crea una nueva estructura de carpetas y archivo: `src/app/api/events/product/route.js`

```javascript
// src/app/api/events/product/route.js
import { connectDB } from '@/utils/connectDB';
import { NextResponse } from 'next/server';
import { currentUser } from '@clerk/nextjs/server';
import { EventProduct } from '@/utils/models/eventProductSchema';
import { Product } from '@/utils/models/productSchema'; // Para validar que el producto exista
import { User } from '@/utils/models/userSchema'; // Para obtener el userId si está logueado

export async function POST(req) {
  try {
    await connectDB();
    const clerkUser = await currentUser();
    let appUserId = null;

    if (clerkUser) {
      const email = clerkUser.emailAddresses[0]?.emailAddress;
      if (email) {
        const user = await User.findOne({ email: email });
        if (user) {
          appUserId = user._id;
        }
      }
    }

    const body = await req.json();
    const { productId, sellerId, source, pageUrl } = body; // pageUrl es opcional

    if (!productId || !sellerId) {
      return NextResponse.json(
        { message: 'ProductId y SellerId son requeridos' },
        { status: 400 }
      );
    }

    // Opcional: Validar que el producto y vendedor existen
    const productExists = await Product.findById(productId);
    if (!productExists) {
      // podrías decidir registrar el evento igualmente, o no.
      console.warn(`Intento de registrar evento para producto no existente: ${productId}`);
      // return NextResponse.json({ message: 'Producto no encontrado' }, { status: 404 });
    }
    // Similar validación para sellerId si es necesario

    const newEvent = new EventProduct({
      productId,
      sellerId,
      userId: appUserId, // Será null si no está logueado o no se encuentra
      source: source || 'whatsapp', // Por defecto whatsapp si no se envía
      eventTimestamp: new Date(),
      // pageUrl: pageUrl || req.headers.get('referer') // Podrías obtener la URL de referencia
    });

    await newEvent.save();

    return NextResponse.json(
      { message: 'Evento registrado exitosamente', event: newEvent },
      { status: 201 }
    );
  } catch (error) {
    console.error('Error al registrar evento:', error);
    return NextResponse.json(
      { message: 'Error interno del servidor', error: error.message },
      { status: 500 }
    );
  }
}

export async function GET(req) {
  try {
    await connectDB();
    const url = new URL(req.url);
    const productId = url.searchParams.get('productId');
    const sellerId = url.searchParams.get('sellerId');
    const userId = url.searchParams.get('userId');

    let filter = {};
    if (productId) filter.productId = productId;
    if (sellerId) filter.sellerId = sellerId;
    if (userId) filter.userId = userId;

    const events = await EventProduct.find(filter)
      .populate('productId', 'name price') // Popula algunos datos del producto
      .populate('sellerId', 'businessName') // Popula algunos datos del vendedor
      .populate('userId', 'name email') // Popula algunos datos del usuario
      .sort({ eventTimestamp: -1 }); // Más recientes primero

    return NextResponse.json({ events }, { status: 200 });
  } catch (error) {
    console.error('Error al obtener eventos:', error);
    return NextResponse.json(
      { message: 'Error interno del servidor', error: error.message },
      { status: 500 }
    );
  }
}
```

**3. Modificación de Componentes Frontend**

Vamos a crear una función helper para registrar el evento y luego llamarla desde los botones.

**Función Helper (puedes ponerla en `src/utils/utilFn.js` o un archivo dedicado a helpers de API):**

```javascript
// src/utils/eventLogger.js o similar
export const logProductEvent = async (productId, sellerId, source = 'whatsapp') => {
  try {
    const response = await fetch('/api/events/product', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        productId,
        sellerId,
        source,
        // Opcional: pageUrl: window.location.href
      }),
    });

    if (!response.ok) {
      const errorData = await response.json();
      console.error('Error al registrar evento:', errorData.message);
    } else {
      // const data = await response.json();
      // console.log('Evento registrado:', data.message);
    }
  } catch (error) {
    console.error('Error de red al registrar evento:', error);
  }
};
```

**`ProductModal.jsx`:**

```jsx
/* eslint-disable @next/next/no-img-element */
'use client';
import Carousel from '@/components/Carousel';
import { parseIfJSON, priceFormat } from '@/utils/utilFn';
import React, { memo, useEffect, useState } from 'react';
import {
  TbChevronLeft,
  TbHeart,
  TbBrandWhatsapp,
  TbShare2,
} from 'react-icons/tb';
import TableSchema from '@/components/seller/index/table/TableSchema';
import ShareButton from './share/ShareButton';
import SellerModal from '@/components/seller/index/SellerModal';
import AvailabilityBadge from '@/components/availability/AvailabilityBadge';
import { sendGAEvent } from '@next/third-parties/google';
import { logProductEvent } from '@/utils/eventLogger'; // IMPORTAR LA NUEVA FUNCIÓN

function ProductModal({ product, theKey }) {
  const [name, setName] = useState('');
  const [description, setDescription] = useState('');
  const [price, setPrice] = useState(0);
  const [availability, setAvailability] = useState('');
  const [images, setImages] = useState([]);
  const [seller, setSeller] = useState({});
  const [schedules, setSchedules] = useState([]);
  const [sellerModalId, setSellerModalId] = useState(null);

  useEffect(() => {
    if (product) {
      setName(product.name || '');
      setDescription(product.description || '');
      setPrice(product.price || 0);
      setAvailability(product.availability || '');
      setImages(product.images || []);
      setSeller(product.sellerId || {}); // product.sellerId ya es el objeto del vendedor
      setSchedules(product.schedules || []);

      sendGAEvent('event', 'product_click', {
        action: 'Clicked Product',
        product_name: product.name,
        product_price: product.price,
        seller_name: product.sellerId?.businessName || '',
        product_id: product._id,
      });
    }
  }, [product]);

  const handleShowModal = () => {
    document.getElementById('my_modal_1_product').showModal();
  };

  const handleWhatsAppClick = () => {
    if (product && product._id && seller && seller._id) {
      logProductEvent(product._id, seller._id, 'whatsapp'); // LLAMAR AL REGISTRO DE EVENTO
    }
    // El GA event ya estaba aquí, mantenlo o decide si es redundante
    sendGAEvent('event', 'click_whatsapp_product', {
      action: 'Clicked WhatsApp Link',
      product_name: name,
      product_id: product._id,
      seller_name: seller.businessName,
    });
    // La navegación a WhatsApp se manejará por el href del <a> tag
  };

  return (
    <div>
      <dialog
        id={`product_modal_${theKey}`}
        className='modal modal-top h-dvh backdrop-blur-md'
      >
        <ShareButton data={product} type='product' />
        {product ? (
          <>
            <div className='modal-box rounded-none bg-primary p-0 relative h-full modal-width shadow-lg'>
              {/* ... resto del modal ... */}
              <div className='sticky top-0 left-0'>
                <div className='absolute w-full z-10'>
                  <div className='modal-action m-0 justify-between p-2'>
                    <button
                      className='btn btn-circle'
                      onClick={() => {
                        document
                          .getElementById(`product_modal_${theKey}`)
                          .close();
                      }}
                    >
                      <TbChevronLeft className='icon' />
                    </button>
                  </div>
                </div>
                <SellerModal seller={sellerModalId} set={setSellerModalId} />
                <Carousel key={product._id} images={images} _id={product._id} />
              </div>

              <div className='relative h-auto bg-inherit'>
                <div className='bg-primary rounded-t-3xl w-full absolute -top-8 flex flex-col gap-2 pt-6'>
                  <div className='flex flex-col pb-56 gap-2'>
                    <div className='flex flex-col px-6 gap-1'>
                      <h2 className='text-lg font-semibold break-words'>
                        {name}
                      </h2>
                      <AvailabilityBadge availability={availability} />
                    </div>
                    <p className='text-[14px] text-secondary px-6 text-balance whitespace-pre-wrap'>
                      {parseIfJSON(description)}
                    </p>
                    <button
                      className='btn max-w-min flex-nowrap mx-6'
                      onClick={() => {
                        const newSeller = { ...seller, schedules }; // seller ya es el objeto
                        setSellerModalId(newSeller);
                        document.getElementById('seller_modal').showModal();
                      }}
                    >
                      <div className='rounded-full size-10 overflow-hidden'>
                        <img
                          className='img-full'
                          src={seller.logo} // Asumiendo que seller.logo existe
                          alt='Imagen del publicador del producto'
                        />
                      </div>
                      <p className='my-card-subtitle !text-[14px] text-nowrap'>
                        {seller.businessName}
                      </p>
                    </button>
                    <div>
                      <h2 className='card-title px-6'>Horario</h2>
                      {schedules && <TableSchema schedules={schedules} />}
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div className='fixed bottom-0 h-auto w-full'>
              <div className='bg-gray-200 rounded-t-3xl p-4 flex flex-col h-auto justify-center modal-width shadow-2xl shadow-black drop-shadow-2xl'>
                <h3 className='font-bold text-lg'>{priceFormat(price)}</h3>
                <div className='pt-2'>
                  <a
                    className='btn btn-primary w-full'
                    target='_blank'
                    href={`https://wa.me/+57${encodeURIComponent(
                      seller?.phoneNumber || ''
                    )}?text=${encodeURIComponent(
                      `Hola ${
                        seller?.businessName || 'estimado vendedor'
                      }, te vi en Mercampus. Estoy interesado en el producto ${name}. Podrías decirme dónde te encuentras?`
                    )}`}
                    aria-label={`Contactar a ${
                      seller?.businessName || 'el vendedor'
                    } por WhatsApp`}
                    onClick={handleWhatsAppClick} // ACTUALIZADO
                  >
                    Contactar por WhatsApp <TbBrandWhatsapp className='icon' />
                  </a>

                  <button
                    className='btn btn-secondary w-full mt-2'
                    onClick={handleShowModal}
                  >
                    Recomendar a un amigo <TbShare2 className='icon' />
                  </button>
                </div>
              </div>
            </div>
          </>
        ) : (
          // ... resto del componente sin producto ...
          <div className='relative'>
            <div className='absolute w-full z-10'>
              <div className='modal-action m-0 justify-between p-2'>
                <form method='dialog'>
                  <button className='btn btn-circle'>
                    <TbChevronLeft className='icon' />
                  </button>
                </form>
                <button className='btn btn-circle'>
                  <TbHeart className='icon' />
                </button>
              </div>
            </div>
            <h2 className='font-medium text-pretty'>
              Algo salió mal, por favor intente de nuevo
            </h2>
          </div>
        )}
      </dialog>
    </div>
  );
}

export default memo(ProductModal);
```

**`ProductPage.jsx`:**

```jsx
'use client';

import AvailabilityBadge from '@/components/availability/AvailabilityBadge';
import Carousel from '@/components/Carousel';
import TableSchema from '@/components/seller/index/table/TableSchema';
import SellerModal from '@/components/seller/index/SellerModal';
import ShareButton from '@/components/products/share/ShareButton';
import { parseIfJSON, priceFormat } from '@/utils/utilFn';
import { useParams, useRouter } from 'next/navigation';
import { useEffect, useState } from 'react';
import {
  TbBrandWhatsapp,
  TbChevronLeft,
  TbHeart,
  TbLoader,
  TbShare2,
} from 'react-icons/tb';
import { logProductEvent } from '@/utils/eventLogger'; // IMPORTAR LA NUEVA FUNCIÓN
// Importa sendGAEvent si también lo usas aquí
// import { sendGAEvent } from '@next/third-parties/google';


const ProductPage = ({ id }) => {
  const [product, setProduct] = useState(null);
  const [seller, setSeller] = useState({}); // El objeto seller completo
  const [schedules, setSchedules] = useState([]);
  const [sellerModalId, setSellerModalId] = useState(null);
  const [loading, setLoading] = useState(false);

  const router = useRouter();

  useEffect(() => {
    fetchProduct(id);
  }, [id]);

  const fetchProduct = async id => {
    setLoading(true);
    if (id) {
      await fetch(`/api/products/${id}`)
        .then(res => res.json())
        .then(data => {
          setProduct(data);
          if (data && data.sellerId) { // Asegurarse que data.sellerId existe
            setSeller(data.sellerId); // Guardar el objeto seller poblado
          }
          if (data && data.schedules) {
            setSchedules(data.schedules);
          }
        })
        .catch(error => {
          console.error("Error fetching product:", error);
          setProduct(null); // Manejar el caso de error
        });
    }
    setLoading(false);
  };

  // Este useEffect ya no es necesario si seteamos seller y schedules en fetchProduct
  // useEffect(() => {
  //   if (product && product.sellerId) {
  //     setSeller(product.sellerId);
  //     setSchedules(product.schedules);
  //   }
  // }, [product]);

  const handleShowModal = () => {
    document.getElementById('my_modal_1_product').showModal();
  };

  const handleWhatsAppClick = () => {
    if (product && product._id && seller && seller._id) {
      logProductEvent(product._id, seller._id, 'whatsapp'); // LLAMAR AL REGISTRO DE EVENTO
    }
    // Si usas GA aquí también:
    // sendGAEvent('event', 'click_whatsapp_product_page', {
    //   action: 'Clicked WhatsApp Link on Page',
    //   product_name: product?.name,
    //   product_id: product?._id,
    //   seller_name: seller?.businessName,
    // });
    // La navegación a WhatsApp se manejará por el href del <a> tag
  };


  return (
    <div>
      {loading ? (
        <div className='fixed inset-0 flex items-center justify-center z-50'>
          <div className='flex justify-center'>
            <span className='loading loading-infinity loading-lg bg-primary-orange'></span>
          </div>
        </div>
      ) : (
        <dialog id='product_modal' className='modal modal-top modal-open h-dvh'>
          <ShareButton data={product} type='product' />
          {product ? (
            <>
              <div className='modal-box w-full h-full rounded-none bg-primary p-0 relative'>
                {/* ... resto del modal ... */}
                <div className='sticky top-0 left-0'>
                  <div className='absolute w-full z-10'>
                    <div className='modal-action m-0 justify-between p-2'>
                      <button
                        className='btn btn-circle'
                        onClick={() => {
                          router.push('/antojos');
                        }}
                      >
                        <TbChevronLeft className='icon' />
                      </button>
                    </div>
                  </div>
                  <SellerModal seller={sellerModalId} set={setSellerModalId} />
                  {product && product.images && (
                    <Carousel
                      key={product._id}
                      images={product.images}
                      _id={product._id}
                    />
                  )}
                </div>

                <div className='relative h-auto bg-inherit'>
                  <div className='bg-primary rounded-t-3xl w-full absolute -top-8 flex flex-col gap-2 pt-6'>
                    <div className='flex flex-col pb-32 gap-2'>
                      <div className='flex flex-col px-6 gap-1'>
                        <h2 className='text-lg font-semibold break-words'>
                          {product.name}
                        </h2>
                        <AvailabilityBadge
                          availability={product.availability}
                        />
                      </div>
                      <p className='text-[14px] text-secondary px-6 text-balance whitespace-pre-wrap'>
                        {parseIfJSON(product.description)}
                      </p>
                      <button
                        className='btn max-w-min flex-nowrap mx-6'
                        onClick={() => {
                          // seller ya es el objeto completo, solo necesitamos añadirle los schedules del producto actual
                          const newSellerModalData = {
                            ...seller, // seller ya es el objeto del vendedor
                            schedules: schedules, // usa los schedules del estado actual
                          };
                          setSellerModalId(newSellerModalData);
                          document.getElementById('seller_modal').showModal();
                        }}
                      >
                        <div className='rounded-full size-10 overflow-hidden'>
                          <img
                            className='img-full'
                            src={seller.logo} // seller ya es el objeto poblado
                            alt={'Imagen del publicador del producto '}
                          />
                        </div>
                        <p className='my-card-subtitle !text-[14px] text-nowrap'>
                          {seller.businessName}
                        </p>
                      </button>
                      <div className=''>
                        <h2 className='card-title px-6'>Horario</h2>
                        {schedules && <TableSchema schedules={schedules} />}
                      </div>
                    </div>
                  </div>
                </div>
              </div>
              <div className='bg-gray-200 rounded-t-3xl pt-4 fixed bottom-0 w-full h-auto px-6 shadow-2xl shadow-black drop-shadow-2xl'>
                <div className='flex flex-col h-full justify-center'>
                  <h3 className='font-bold text-lg'>
                    {priceFormat(product.price)}
                  </h3>
                  <div className='py-4'>
                    <a
                      className='btn btn-primary w-full'
                      target='_blank'
                      href={`https://wa.me/+57${encodeURIComponent(
                        seller?.phoneNumber || ''
                      )}?text=${encodeURIComponent(
                        `Hola ${
                          seller?.businessName || 'estimado vendedor'
                        }, te vi en Mercampus. Estoy interesado en el producto ${
                          product.name
                        }. Podrías decirme dónde te encuentras?`
                      )}`}
                      aria-label={`Contactar a ${
                        seller?.businessName || 'el vendedor'
                      } por WhatsApp`}
                      onClick={handleWhatsAppClick} // ACTUALIZADO
                    >
                      Contactar por WhatsApp{' '}
                      <TbBrandWhatsapp className='icon' />
                    </a>
                    <button
                      className='btn btn-secondary w-full mt-2'
                      onClick={handleShowModal}
                    >
                      Recomendar a un amigo <TbShare2 className='icon' />
                    </button>
                  </div>
                </div>
              </div>
            </>
          ) : (
            <div className=''></div> // Contenido cuando no hay producto
          )}
        </dialog>
      )}
    </div>
  );
};

export default ProductPage;
```

**Consideraciones Clave y Mejoras:**

1.  **`sellerId` en el Frontend:**
    *   En `ProductModal.jsx`, `product.sellerId` ya parece ser el objeto completo del vendedor (basado en `product.sellerId?.businessName`). Así que `seller._id` (donde `seller` es `product.sellerId`) o `product.sellerId._id` es lo que necesitas.
    *   En `ProductPage.jsx`, el `fetchProduct` debería poblar `sellerId` para que `product.sellerId` sea el objeto del vendedor. He ajustado el `fetchProduct` para que guarde `data.sellerId` en el estado `seller`. Así `seller._id` estará disponible.
2.  **Función `logProductEvent`:** Es asíncrona, pero no es necesario `await` su llamada en el `onClick` si no quieres bloquear la navegación a WhatsApp. El evento se registrará en segundo plano.
3.  **Manejo de Errores:** La función `logProductEvent` tiene un `try...catch` básico. Puedes expandirlo si necesitas una lógica más compleja.
4.  **`userId`:** El endpoint API intenta obtener el `userId` a partir del `clerkUser`. Si el usuario no está logueado, `userId` será `null` en la base de datos, lo cual es correcto según el esquema.
5.  **Atomicidad:** El registro del evento y la redirección a WhatsApp son dos acciones separadas. Si la API de registro de eventos falla, el usuario igual será redirigido a WhatsApp. Esto suele ser el comportamiento deseado (priorizar la acción del usuario).
6.  **Ruta de la API:** He usado `/api/events/product`. Puedes ajustarla si prefieres otra estructura.
7.  **GET Endpoint:** Añadí un endpoint `GET` básico para `/api/events/product` que te permitiría consultar los eventos registrados, por ejemplo, para un panel de administración.

Con estos cambios, cada vez que un usuario haga clic en un botón de "Contactar por WhatsApp", se enviará una solicitud a tu API para registrar el evento antes de que el navegador lo redirija a WhatsApp.