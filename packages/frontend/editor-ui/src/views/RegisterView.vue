<script lang="ts" setup>
import AuthView from '@/views/AuthView.vue';
import { useToast } from '@/composables/useToast';

import { ref } from 'vue';
import type { IFormBoxConfig } from '@/Interface';
import { VIEWS } from '@/constants';
import { useUIStore } from '@/stores/ui.store';
import { useUsersStore } from '@/stores/users.store';
import { useI18n } from '@/composables/useI18n';
import { useRouter } from 'vue-router';

const uiStore = useUIStore();
const usersStore = useUsersStore();

const toast = useToast();
const i18n = useI18n();
const router = useRouter();

const FORM_CONFIG: IFormBoxConfig = {
	title: i18n.baseText('auth.register.title'),
	buttonText: i18n.baseText('auth.register.buttonText'),
	redirectText: i18n.baseText('auth.register.signinLink'),
	redirectLink: '/signin',
	inputs: [
		{
			name: 'email',
			properties: {
				label: i18n.baseText('auth.email'),
				type: 'email',
				required: true,
				validationRules: [{ name: 'VALID_EMAIL' }],
				autocomplete: 'email',
				capitalize: true,
				focusInitially: true,
			},
		},
		{
			name: 'firstName',
			properties: {
				label: i18n.baseText('auth.firstName'),
				maxlength: 32,
				required: true,
				autocomplete: 'given-name',
				capitalize: true,
			},
		},
		{
			name: 'lastName',
			properties: {
				label: i18n.baseText('auth.lastName'),
				maxlength: 32,
				required: true,
				autocomplete: 'family-name',
				capitalize: true,
			},
		},
		{
			name: 'password',
			properties: {
				label: i18n.baseText('auth.password'),
				type: 'password',
				validationRules: [{ name: 'DEFAULT_PASSWORD_RULES' }],
				required: true,
				infoText: i18n.baseText('auth.defaultPasswordRequirements'),
				autocomplete: 'new-password',
				capitalize: true,
			},
		},
		{
			name: 'agree',
			properties: {
				label: i18n.baseText('auth.agreement.label'),
				type: 'checkbox',
			},
		},
	],
};

const loading = ref(false);

async function onSubmit(values: { [key: string]: string | boolean }) {
	try {
		loading.value = true;
		await usersStore.registerUser({
			email: values.email as string,
			firstName: values.firstName as string,
			lastName: values.lastName as string,
			password: values.password as string,
		});

		if (values.agree === true) {
			try {
				await uiStore.submitContactEmail(values.email.toString(), values.agree);
			} catch {}
		}

		await router.push({ name: VIEWS.HOMEPAGE });
	} catch (error) {
		toast.showError(error, i18n.baseText('auth.register.error'));
	}
	loading.value = false;
}
</script>

<template>
	<AuthView
		:form="FORM_CONFIG"
		:form-loading="loading"
		data-test-id="register-form"
		@submit="onSubmit"
	/>
</template>
